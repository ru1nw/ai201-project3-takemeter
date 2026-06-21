# planning.md

## community

The community I picked is a subreddit called "r/theprivacymachine". This is a
privacy and security centered community where users discuss anything related to
how to stay private and secure in the digital age. Contents range from privacy
news to tool guides, and users appreciate helpful and detailed posts that are
education or elicit meaningful discussions.

## labels

These labels are the main 4 types of posts that can be found on
r/theprivacymachine. Users of the subreddit frequently share any facts and/or
opinions on the subreddit, so I created 4 labels where 2 are more towards facts
(guide & news) and 2 opinions (experience, discussion).

### `guide`

the post is educational. it serves to inform the readers how to achieve a
particular goal, such as picking a service, following a series of steps, or
configuring a tool.

examples: "Best VPN 2026 tried and tested", "[Guide] How to bypass social media
ban in Australia without ID"

### `news`

the post is about a recent development. it must have a URL pointing to a
credible source that describes what happened, and the post focuses on the
content of the webpage the URL points to rather than something else.

examples: "Australia wants to ban AI apps and search engine results for AI
services", "UK considering banning kids from speaking to strangers in Fortnite
and Roblox"

### `experience`

the post tells a story. it surrounds the unique experience of the poster (or
someone they know).

examples: "Voice call with scammer can clone your voice now", "cult of the dead
cow from back in the day"

### `discussion`

the post stimulates replies. it could be a question, take, or argument.

examples: "how to mass delete emails on gmail?", "Do people massively
overestimate what incognito mode actually does?", "Looking for alternatives to
spotify that don't sell my listening data"

## edge cases

*   "Snapchat told me they don't store my snaps. So why did they hand 3 years of
    them over to law enforcement?" 
    *   This looks like discussion, but it should be labeled as experience
        because the content of the post actually shares the OP's experience
        about the event. The question is actually a rhetorical one.
*   Your AI Agent isn't your friend, it’s a data exfiltration goldmine.
    *   This looks like news, but it should be labeled as discussion because the
        OP is simply using a recent development as a backdrop to ask a question
        in the post content without sharing any links.
*   Epic Games Store is literal Spyware and worse.
    *   This looks like news, but it should be labeled as discussion because the
        URL that OP shared points to another Reddit post, which is not a
        credible source.
*   Watch F1 TV with a VPN and get it cheaper
    *   This looks like experience, but it should be labeled as guide because
        the post is actually steps that can be reproduced to solve a problem,
        while having a comparison table and all. Although the post starts with a
        personal anecdote, the post's main purpose is to teach readers
        something.

## Data collection plan

*   *Where will you collect examples?* subreddit r/theprivacymachine
*   *How many per label?* 50 per label
*   *What will you do if a label is underrepresented after 200 examples?*
    merge or delete label

## Evaluation metrics

*Which metrics will you use to evaluate your model and why are those the right
ones for this specific task?*

upvotes and comment counts are also good metrics to evaluate if a post is a good
one or not.

## Definition of success

*What performance would make this classifier genuinely useful?*

a >80% accuracy rate would make this classifier a useful one.

*What would you accept as "good enough" for deployment in a real community
tool?*

a good enough would be a >50% accuracy rate, since there are other engagement
metrics that can be used to tell if a post if good.

## AI Tool Plan

### Label stress-testing

I will give Claude the label definitions and edge case examples so it can
generate some boundary cases for me to label and feed back to LLM so it knows
what to do when encountering similar cases.

### Annotation assistance

I will use Claude to pre-label ~50 examples to review its effectiveness. For
posts that are pre-labeled I will make a note in the dataset csv.

### Failure analysis

I will give a list of wrong LLM predictions to Claude and ask it to identify
patterns, which I will verify myself by writing down and decide if I should
rewrite label definitions then compare our analyses. I will then feed it back to
the LLM so it can improve further.