# Why?

Today, GFGR's Convention Committee has three communications tools, all of which are unstructured: Facebook Messenger, ProBoards, and the regular ConCom meetings.

There are problems with the way we use these tools but I'm going to focus here on our big lack: **structured** communications.

We have no place to store documentation about our processes or to do project management work with action items assigned to people with due dates and structured in project milestones.

It's a testament to the dedication of GFGR's ConCom and Board that we have been able to succeed so well without any structured communications tools or archiving systems in place.

## Why GitHub?

So why in the world would I suggest GitHub, a tool for software development? Isn't this a completely sideways use of the tool?

### Project Management

I have considered other options, especially on the project management side, and there are definitely some contenders that are either free or would be free to non-profits like ours. Trello is probably the best choice but, to be frank, it is a little **too** flexible for the GFGR ConCom members. We need to keep people on rails a bit more than Trello.

Unfortunately, the other options seem to have too much structure to them. I've seen this happen multiple times in my career where a task-entry form with too many fields (even if they're not required) causes people to close the form instead of fill it out--and this is with people whose jobs **require** them to fill these things out and they still ignore them as much as they can.

### Documentation and Archives

We also have other options for documentation but everything that is free (like Google Drive or OneDrive) ends up being tied to individual accounts and there's no single central administration function unless we pay a lot to create a business account and then require people to use special GFGR Google or Microsoft accounts to interact with our content. Here again, I have a lot of experience with this through work and it's a big pain to have a personal account and a work account and juggle between them.

With GitHub, we can have an unlimited number of users and private repositories since we're a 501(c)3 non-profit. Documentation is written in a markup format called Markdown. GitHub has their own "flavor": https://guides.github.com/features/mastering-markdown/

It is mostly just plain text with a few special punctuation characters to add formatting.

One of the great things about GitHub, to me, is having all previous versions of changes stored, along with records of who made edits and an easy way to see the differences between versions.

## Example

If you're at all interested in this, I'll take Don's [most recent meeting notes](http://gfgr.proboards.com/thread/191/concom-9-20-2017) and put them into this Sandbox repo along with action items as issues to let you see what some of the possibilities are.

We can talk about whether to use the Wiki or whether to put documents directly into a repository. You can edit both on the Web but would need to have docs in a repo that you clone to work on them offline--I'm both giddy at and terrified of the idea of teaching Don how to clone a repo, make changes and commit them, and then push them back to GitHub.

### 2017-09-20 ConCom Meeting Minutes

- https://github.com/GFGR/sandbox/issues/7

I created labels for each subcommittee and a couple of milestones for tracking stuff. I created the meeting minutes as an issue (with a ConCom Meeting Minutes label) since it will be easy to find all meeting minutes in the future just by [filtering on that label.](https://github.com/GFGR/sandbox/labels/ConCom%20Meeting%20Minutes)

We can do the same kind of filtering by milestone or by subcommittee or, when we have peoples' accounts here, by the person to which something is assigned, or to [anything that is unassigned](https://github.com/GFGR/sandbox/issues?q=is%3Aopen+is%3Aissue+no%3Aassignee) (which is everything right now).
## Conclusion

Maybe I'm crazy for thinking we can make GitHub work for this. Regardless of what tool we choose, I'm convinced that we must have a way to manage our structured communication: **our documentation and our action items.**

## Some non-code-based examples of using GitHub

- As an example of what our plans could look like, see [this plan for VS Code's September milestone.](https://github.com/Microsoft/vscode/issues/34160) Yes, it's a software project, but I think it shows a nice example of how to use milestones, labels, and links to specific issues to provide a nice summary.
- http://www.makeuseof.com/tag/just-coders-9-ways-use-github-creative-work/
- https://www.itworld.com/article/2822952/open-source-tools/142227-Gitty-up-12-things-other-than-programming-code-that-are-managed-on-GitHub.html
- https://www.wired.com/2013/09/github-for-anything/

