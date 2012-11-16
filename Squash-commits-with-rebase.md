1. Invoke interactive **rebase** of **n** last commits (replace **n** with a number)
```git
git rebase -i HEAD~n
```
2. Pick (keep) commits with command "pick" or "p"
3. Squash commits together with command "squash" or "s"
4. Save and exit editor
5. Git performs given rebase