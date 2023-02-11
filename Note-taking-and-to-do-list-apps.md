## GitHub
I recommend GitHub for both note-taking and keeping to-do lists. GitHub was originally created for software engineers to organize and share code, but it happens to have features that are perfect for keeping to-do lists and taking notes, even if you aren't doing any coding at all.

### Workflow
Here's how I've been doing things:
- **Use [Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) for to-do lists and notes**
  - Open a new issue for each to-do item.
  - Post comments on the issue with your notes as you work on the task. In this way, each issue starts as just a to-do item but then becomes a thread with notes as you go.
  - Close the issue when the task has been completed to move it out of sight to the "closed" tab, but where it's always accessible if you want to go back and look at any of your completed tasks.
  - Optionally, add [labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels) to your issues to be able to filter them by type. Be sure to add your own labels that make sense for your type of work, because the default labels are related to software engineering. [Labeler](https://github.com/Zebiano/Labeler) is a way to programmatically replace labels on a bunch of your repos.
- **Use [Wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis) as a knowledge base**
  - For recording results, knowledge, or instructions that you expect to want to come back to in the future (or that you want other people to be able to easily access), you can add a page to the repo's wiki and write whatever notes you want there.
  - You can add as many separate pages to the wiki as you want. Pages can link to one another easily, e.g. here's a link to the [[Citation managers]] page.
  - Keep a [Table of Contents](https://github.com/jasper-tms/science-utils/wiki#table-of-contents) on your Wiki's home page so it's easy to navigate.
- **Have multiple repositories with defined scopes**
  - You can have one repo for all your notes and to-do list items, or you can make separate repos with different scopes. For instance, if you work on two unrelated projects, it might make sense to have separate repos for the two. I find it easier to stay organized with my notes and to-do lists split into separate repos for separate projects/topics.
- **File storage**
  - Given that GitHub repos are first and foremost intended for storing code, you can also upload files to your repo. GitHub limits each file to be <100MB in size, so it's not suitable for storing large amounts of data, but you certainly can upload things like images, pdfs, text files, Word documents, PowerPoint/Keynote slides (as long as they're not too big), etc, and GitHub will happily store them for you, with version control and timestamps and all.
- **Permissions**
  - Give other people read access to your repo if you want them to be able to see its content and open issues.
  - Give other people read+write access to your repo if you want them to be able to see its contents, open and close issues, edit the wiki, and add/edit/remove files in the file storage.

### Pros and cons

#### Advantages
- Timestamps: Every time you add or edit anything, the time that you made the edit is recorded by GitHub. You can't change these timestamps, so no one (not you, not your boss, not the patent lawyers) should ever doubt that they're correct.
- Version history: It's easy to go look at any previous version of a note or comment. Old versions are never deleted.
- Cloud-based: With everything stored on GitHub's servers, you can access your notes and to-do lists from anywhere (including the GitHub mobile app), and easily share them with anyone. If your personal computer breaks or gets lost, you don't lose any data since the files aren't stored on your computer.
- Markdown formatting: Markdown has just enough flexibility to allow you to format your notes the way you want (usually), but is simple enough that anyone can learn it quickly.

#### Downsides
- The GitHub mobile app lacks a lot of features. You can interact with issues no problem, but currently (Aug 2022), you can't interact with wikis at all. A reasonable workaround is to instead use your phone's web browser app (Chrome/Safari) to interact with GitHub. Through the browser you can interact with both issues and wikis. It's a bit annoying to not have a better dedicated app, but it's not so bad.
- Lack of fine-grained permissions control. Permissions are controlled only at the level of a repo, meaning you can't just share one wiki page or one issue with someone.


## Alternatives

### Apple Notes
The main advantage of using Apple Notes is that if you have a Mac and an iPhone, it's very easy to move back and forth between taking notes on the two. I used this for many years for this convenience, but now I can't imagine going back.

### [Notion](https://www.notion.so/)
I've heard good things about this but don't know much about it.

### [Obsidian](https://obsidian.md/)
People say good things about this, but I think GitHub has most of the features that Obsidian has and then a lot more. One feature of Obsidian that looks nice that GitHub lacks currently is the [graph view](https://help.obsidian.md/Plugins/Graph+view) that lets you see link relationships between your different notes.

- [ ] TODO add more alternatives