## Documentation

### API References

[Forks](https://developer.github.com/v3/repos/forks/#forks)  
[Commits](https://developer.github.com/v3/repos/commits/#commits)  
[Branches](https://developer.github.com/v3/repos/branches/#get-branch)  
[Traffic](https://developer.github.com/v3/repos/traffic/)  
[Statistics](https://developer.github.com/v3/repos/statistics/)  

### Analytics Ideas

- Stars
- Issues (Pulse data)
- Forks
- Last Update
- Commits Above/Behind Parent

With certain cursors put in the `after` tag, it returns an error. I think maybe it times out searching through the list of forks.

### Available Analytics Fields

**Sort By**

We can only grab 100 repos at a time. We can, however, tell it to give us certain ones first a la `orderBy`. 

Either oldest created or most recently pushed. Can also do most recently "updated" but this is kind of arbitrary and will eventually be deprecated in the API.

**Calculate**

This is how we determine which is the "most popular" repo. Current methods the API exposes:

**Good**
- [x] Watchers
- [ ] Forks: if this fork has been forked, it must have made useful changes
- [x] Issues: if this fork has many open issues, it might be popular
- [ ] PRs
- [ ] Ref: See if anything new has been committed, maybe even backtrace commit history to find +/- from parent
- [x] Stargazers (stars)
- [ ] Last Updated

**Ehh**
- [x] Mentionable Users: if this fork has many mentionable users, it probably has many contributors
- [ ] Commit Comments: if this fork has many commit comments, it's probably popular
- [ ] Disk Usage: could compare to parent, see how much code has been added
- [ ] Milestones
- [ ] Projects
- [ ] Releases