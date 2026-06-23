# ai201-project3-takemeter

## specs summary

### community

I picked "r/theprivacymachine", a subreddit where people share topics about
digital privacy and security. The community is for people who have questions
and facts on data privacy or online security, and posts on this board ranges
from news to personal experience. This is an interesting group to do this
project by observing how good LLM can differentiate between a good contribution
and noise.

### label taxonomy

#### discussion

the post stimulates replies. it could be a take, argument or story. questions
that don't belong to the `qa` label (vague or rhetorical question, subjective or
preferential answer, poster has their own answers to the question, etc.) also
count as discussions.

examples: "Do people massively overestimate what incognito mode actually does?",
"Looking for alternatives to spotify that don't sell my listening data"

#### guide

the post is educational. it serves to inform the readers how to achieve a
particular goal, such as picking a service, following a series of steps, or
configuring a tool.

examples: "Best VPN 2026 tried and tested", "[Guide] How to bypass social media
ban in Australia without ID"

#### news

the post is about a recent development. it must have a URL pointing to a
credible source that describes what happened, and the post focuses on the
content of the webpage the URL points to rather than something else.

examples: "Australia wants to ban AI apps and search engine results for AI
services", "UK considering banning kids from speaking to strangers in Fortnite
and Roblox"

#### qa

the post asks question(s) that has a single definitive and objective answer or
subset of answers. the answer to the question(s) should not be controversial.

examples: "how to mass delete emails on gmail?", "Windows cmd commands to avoid"

### data collection

I hand-scraped 235 posts (title, external link, time, poster, content) from
[r/theprivacymachine](https://www.reddit.com/r/theprivacymachine/)

### labeling process

Labels are manually labeled.

### label distribution

The forum has significantly more `discussion` type posts, so the dataset also
contains more `discussion`.

| label        | count | distribution |
| ------------ | :---: | :----------: |
| `discussion` | 97    | 41.3%        |
| `guide`      | 41    | 17.4%        |
| `news`       | 53    | 22.6%        |
| `qa`         | 44    | 18.7%        |

### edge examples

*   "Voice call with scammer can clone your voice now"
    *   This looks like `news`, but it should be labeled as `discussion` because
        the content of the post actually shares the OP's experience about the
        event without sharing any verifiable source. 
*   "Are both CloudFlare and Quad9 Good Options?"
    *   This looks like `discussion`, but it should be labeled as `guide`
        because the URL that OP shared points to a blog discussing picking
        between services.
*   "Digital footprint meaning and how to lessen its scale?"
    *   This looks like `qa`, but it should be labeled as `discussion` because
        the poster has their own opinion about the topic and wish to discuss it,
        and not all questions has a set of definitive answers.

### fine-tuning approach

-   *base model*
    -   `distilbert-base-uncased`
-   *training setup*
    -   the 235-post dataset is split into 70% training, 15% validation,
        and 15% testing for each label. Then the base model is fine-tuned using
        15 epochs, learning rate of $2e-5$, and `per_device_train_batch_size` of
        16.
-   The only hyperparameter I didn't use the default value of is the number of
    epochs. The default of 3 didn't improve the base model at all, and it only
    started to gain meaningful improvement after epoch 4. I picked epoch 15 as a
    stopping point since per-epoch accuracy plateaus after this and validation
    loss was at the minimum, meaning the model was right before starting to
    overfit.

### baseline description

system prompt:

```
You are classifying posts from "r/theprivacymachine".
Assign each post to exactly one of the following categories.

"discussion": the post stimulates replies.
              it could be a take, argument or story. questions that don't belong
              to the "qa" label (vague or rhetorical question, subjective or
              preferential answer, poster has their own answers to the question,
              etc.) also count as discussions.
Example: "how to mass delete emails on gmail?",
         "Do people massively overestimate what incognito mode actually does?",
         "Looking for alternatives to spotify that don't sell my listening data"

"guide": the post is educational.
         it serves to inform the readers how to achieve a particular goal, such
         as picking a service, following a series of steps, or configuring a
         tool.
Example: "Best VPN 2026 tried and tested",
         "[Guide] How to bypass social media ban in Australia without ID"

"news": the post is about a recent development.
        it must have a URL pointing to a credible source that describes what
        happened, and the post focuses on the content of the webpage the URL
        points to rather than something else.
Example: "Australia wants to ban AI apps and search engine results for AI
         services", "UK considering banning kids from speaking to strangers in
         Fortnite and Roblox"

"qa": the post asks question(s) that has a single definitive and objective
      answer or subset of answers. the answer to the question(s) should not be
      controversial.
Example: "how to mass delete emails on gmail?", "Windows cmd commands to avoid"

Respond with ONLY the label name.
Do not explain your reasoning.

Valid labels:
discussion
guide
news
qa
```

Results were collected by using the above prompt in `llama-3.3-70b-versatile`
and repeatedly querying it with a single post. The output should be just a label
and nothing else.

## evaluation report

### baseline results

```
🎯 Baseline accuracy: 0.722  (evaluated on 36/36 parseable responses)

Per-class metrics (baseline):
              precision    recall  f1-score   support

  discussion       0.62      1.00      0.77        15
       guide       0.80      0.57      0.67         7
        news       1.00      0.75      0.86         8
          qa       1.00      0.17      0.29         6

    accuracy                           0.72        36
   macro avg       0.86      0.62      0.64        36
weighted avg       0.80      0.72      0.69        36
```

The baseline model performed about the same for `discussion`, `guide`, and
`news`. No false positives was produced for `news` and `qa` posts, and no false
negatives for `discussion` posts. `qa` performed significantly worse compared to
other 3 labels, as only 1/6 true `qa` post was identified, which was also the
only `qa` label assigned.

My guess was that the baseline model could not comfortably identify `qa`
questions, and since there were a lot more questions labeled `discussion`, the
model predicted most `qa` posts as `discussion`. `news` posts had a dead
giveaway: all `news` post must have an external link, so the baseline model
could safely assume all posts that didn't have external links to not be `news`
and avoid false positives. Since most posts were `discussion`, the model
generated a lot of false positives by assigning this label to non-`discussion`
posts, while not missing any true `discussion` posts.

### fine-tuned results

```
🎯 Fine-tuned model accuracy: 0.694

Per-class metrics (fine-tuned model):
              precision    recall  f1-score   support

  discussion       0.65      0.87      0.74        15
       guide       0.67      0.29      0.40         7
        news       0.80      1.00      0.89         8
          qa       0.67      0.33      0.44         6

    accuracy                           0.69        36
   macro avg       0.70      0.62      0.62        36
weighted avg       0.69      0.69      0.66        36
```

The above result was generated after running for 15 epochs.

### overall accuracy for both models

Overall accuracy lowered by 0.028, or $\frac{1}{36}$, after fine-tuning.

### per-class metrics for both models

Precision went down for all labels but `discussion`, which remained about the
same, meaning that false positives increased across the board.

For `discussion` and `guide`, recall went down, meaning that false negatives
increased, while recall for the other 2 labels observed the opposite trend.

### confusion matrix

| true\pred  | discussion | guide | news | qa   |
| ---------: | :--------: | :---: | :--: | :--: |
| discussion | 13         | 1     | 0    | 1    |
| guide      | 3          | 2     | 2    | 0    |
| news       | 0          | 0     | 8    | 0    |
| qa         | 4          | 0     | 0    | 2    |

### wrong predictions by fine-tuned model

1.  "Anon phone number"
    -   This is a `guide` post predicted as `discussion`. The post serves to
        inform the reader about a tool. Compared to other `guide` posts, this
        one is perhaps shorter and worded more casually, hence the mislabel.
2.  "Aye there any privacy focused equivelants of an amazon firestick?"
    -   This is a `qa` post predicted as `discussion`. The question fits the
        definition of a `qa` post: either there is a small subset of products
        that fit the poster's description or there is none. This is one of the
        many "confusing" ones that look like it could be labeled as either until
        one considers its potential answers.
3.  "Don't trust Google with your personal data. Use Protonmail. Based in
    Switzerland."
    -   This is a `guide` post predicted as `news`. The post serves to inform
        the reader about a tool. There is an external link in this post, which
        could be why it was mislabeled as `news`. The article that the link
        points to, however, does not report about a recent development, so it is
        not a news.

-   *Which labels are being confused?*
    -   The most common error made by the fine-tuned model was identifying `qa`
        as `discussion`, meaning that the model was having trouble picking out
        actual "qa" questions from all questions. It also had trouble
        identifying `guide` posts and assigned 5/7 of them wrong.
-   *Why is that boundary hard?*
    -   The `qa` boundary is hard because if the model was not specifically
        trained to understand the true intent behind those questions, or the
        model could not infer what the answers could be, it would go with what
        the majority of questions are categorized, which would be `discussion`
        in this case.

        The `guide` boundary on the other hand is fuzzy when bordered with
        `discussion` and `news`, perhaps because educational content can be
        framed in many ways.
-   *Is this a labeling problem or a prompt/data problem?*
    -   This could be a boundary definition problem. The boundary is too hard
        for the model to correctly identify `qa` or `guide`.
-   *What would need to change to fix it?*
    -   I believe a model with a better inference ability could perform better.
        More examples might slightly increase the accuracy, but the main
        bottleneck is the model's ability to detect the nuance between an open
        and close question, or read deeper into the semantics rather than
        relying on structures, and that's something only an inference ability
        could do.

### right predictions by fine-tuned model

1.  "Your Car Is Already Talking To You — And Reporting Back 😳" - `discussion` (confidence: 0.57)
    -   This one is correctly labeled as `discussion`. Even though there is an
        "external link", the link points to another reddit post, which is not a
        reputable news source, and the post content is not easily verifiable
        nor is it informing educational content either, so it could not be
        classified as `guide` or `news`, making it `discussion`.
2.  "Black Friday 2025 deals for password managers" - `guide` (confidence: 0.80)
3.  "How VoidStealer bypasses Chrome’s protections to hijack sessions and steal
    data" - `news` (confidence: 0.50)
    -   This one is correctly labeled as `news`. Although the external link in
        this post links to not a news source but a commercial website, the
        website itself is a credible company, thus a credible source of
        information. The article that the post links to is also about a recent
        news.
4.  "anyone here delete gmail account permanently?" - `qa` (confidence: 0.86)

## reflection on what your model captured vs. what you intended it to capture

I intended for the fine-tuned model to more accurately capture the difference
between all 4 labels compared to the base model. I wanted it to be able to tell
what posts are facts (news, guide, qa) and what are opinions (discussion) from
the post title and content. However, the model performed poorly when seeing
`guide` and `qa` posts that looked like `discussion`, or assigning `guide` and
`qa` posts correct labels.

## spec reflection

The spec helped me figure out the label boundaries early by deciding on the
rules to split hard edge cases.

I originally planned to only have 3 labels, but `discussion` was taking up ~65%
of the dataset, so I added the `qa` label and moved some discussions to qa.

## AI usage

no AI was used for filling in the Python notebook, or for writing or
brainstorming this report