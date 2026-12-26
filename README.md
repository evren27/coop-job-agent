# Co-op Job Agent

An AI agent that finds co-op postings for me every morning and rates how well they fit.

## The problem

Hundreds of new jobs go up every day when you're looking for a co-op. I was spending hours reading through postings, only to find out I wasn't qualified or the role and dates didn't match what I needed. I wanted that time back for the applications that were actually worth it.

## What it does

I built this agent with Claude, which also helped me write its instructions. I gave it a profile with my experience, the kind of roles I want and where I'd like my career to go. Every morning it searches for co-op jobs and skips the ones that don't fit, like the wrong dates or a degree I don't have. Then it sends me a short list with each job rated Strong, Medium or Stretch, along with the biggest gap in my profile for that role. I read the list and decide what to apply to.

## How I'm testing it

When I first started using the agent, I noticed it was making mistakes. Some job websites wouldn't let it read the full posting, so it would assume details like the dates, and they turned out to be wrong. It also sent me jobs that asked for things I didn't have, and it put some roles near the top that didn't really line up with what I wanted.

I didn't want to just hope it was getting better, so I'm checking 30 of its postings by hand. For each one I answer five yes or no questions.

1. Is the job real and still open?
2. Is it for Summer 2027?
3. Can I realistically apply?
4. Is it new, or clearly marked as a reminder?
5. Is the rating honest for my profile and the jobs I want?

## What's next

- [ ] Check 30 postings and share the first scores
- [ ] Fix the most common mistake
- [ ] Test it again and compare the results
