# Co-op Job Agent

An AI agent that finds co-op postings for me every morning and rates how well they fit.

## The problem

Hundreds of new jobs go up every day when you're looking for a co-op. I was spending hours sorting through postings that didn't match the role or dates I wanted. I wanted that time back for the applications that were actually worth it.

## What it does

I built this agent with Claude. I gave it the kind of roles I want and where I'd like my career to go. Every morning it searches for co-op jobs, skips the ones that don't fit and sends me a short list with a rating for each one. I read the list and decide what to apply to.

## Testing it

I wanted to know how often the agent gets it right, so I took a random sample of 30 postings it had sent me and had Claude check each one against the original job page.

| Result | Postings |
| --- | --- |
| Right | 20 |
| Wrong | 3 |
| Unclear | 7 |

The main problem was that it sometimes sent me a job without reading the full posting. I changed its rules so it has to tell me when it can't read one instead of guessing.

## What's next

- [x] Test 30 postings
- [x] Fix the most common mistake
- [ ] Test the new version and compare the results
- [ ] Check 30 postings and share the first scores
- [ ] Fix the most common mistake
- [ ] Test it again and compare the results
