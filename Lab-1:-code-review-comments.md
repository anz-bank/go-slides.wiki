Canonical solution: https://goplay.space/#ROAWI5Tpgxp

Helper for very convoluted code:
```go
func fib(n int) {
	if n == 0 {
		// print and return
	}
	sign := // 1 for positive n ; -1 for negative n
	n1, n2 := 1, sign
	for j := 0; j < n*sign; j++ {
		fmt.Fprintln(out, n1)
		n1, n2 = n2, n1+sign*n2
	}
}
```

### Thank you for submitting your PR!

A couple high level comments:
- Fix you PR description
- Fix commit messages
- Limit your number of commit messages to one or two
- Don't forget to `git pull origin <branchname>` 
- No need for a lab this short to use more than one or two commit messages, squash fix-up commits into one or two with 
- Don't commit commented out code
- Don't use global variables that can be scoped local to functions
- Don't commit binaries
- Consider using raw strings
- Consider using a loop instead of recursion 
- Error strings should not be capitalised (see [official recommendations](https://github.com/golang/go/wiki/CodeReviewComments#error-strings))
- Don't forget to pull from `origin`
 
### PR description
Please make sure you use proper Markdown in your PR description and fill it in accordingly:
- You need to create a [new issue](https://github.com/anz-bank/go-course/issues/new) that you reference in your PR description:
`Fixes: #<ISSUE-NUMBER>` this means it will be automatically closed when the PR is merged.
- Please also fill in `Changes proposed in this PR:`

In your case that could look something like:
```
Fixes #<ISSUE-NUMBER>

Review of colleague's PR #<PR-NUMBER>

#### Changes proposed in this PR:
- Implement Lab1 Fibonacci numbers
- Test Lab1
```

### Commit messages
Use `git rebase -i <COMMIT-HASH>` to rework your commits

- Separate subject from body with a blank line
- Limit the subject line to 60 characters
- Use the imperative mood in the subject line
- Do not end the subject line with a period
- Wrap the body at 80 characters
- Use the body to explain what and why vs. how

Just in terms of formatting and grammar your commits should be   
`Lab 1 completed.` => `Complete Lab 1`   
`Built fib code to binary` => `Build fib code to binary`    

### Limit the number of commits to one or two
You can squash several exisiting commits into one with `git rebase -i <COMMIT-HASH>` and `git push -f`. For the future, if you have `fixup` commits use:
`git commit --fixup <COMMIT-HASH>`, `git rebase -i --autosquash <PREVIOUS-COMMIT-HASH>` and `git push -f`

### Don't forget to pull from `origin`
Don't forget to `git pull origin <feature-branch>` seeing as you have clicked `Update branch` on github.com which effectively merges `master` into your feature branch `<feature-branch>` on the remote.

### Consider using raw strings

Consider using raw strings for readability instead of `"1\n1\n2\n3\n5\n8\n13\n"`
```go
`1
1
2
3
5
8
13
`
```

### Loop instead of recursion

It's probably quite hard to write a recursive solution when printing numbers and not just computing them (you will double print). Instead implement a solution using a `for` loop.
