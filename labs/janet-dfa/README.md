# Git basics: Pushing to your fork over SSH

Over HTTPS, `git push` sends you to a browser to sign in to GitHub. With an SSH key, Git signs in for you. Set it up once on each computer you push from. The commands work in Git Bash, PowerShell and the macOS or Linux terminal.

First check whether you already have a key:

```sh
ls ~/.ssh
```

If you see `id_ed25519` and `id_ed25519.pub`, skip to adding it to GitHub. Otherwise create one:

```sh
ssh-keygen -t ed25519 -C "your-email@example.com"
```

The `-C` text is only a label. Press Enter to accept the default file. Then type a passphrase, or press Enter twice for none. A passphrase protects the key if someone copies it, but SSH then asks for it on every push unless you add the key to an [ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). On a computer you share, use one.

Print the public key and copy the whole line, starting with `ssh-ed25519`:

```sh
cat ~/.ssh/id_ed25519.pub
```

On GitHub, open **Settings → SSH and GPG keys → New SSH key**, paste the line into **Key**, name it after this computer and choose **Add SSH key**. Only ever share the `.pub` file: `id_ed25519` without `.pub` is your private key.

Test the connection:

```sh
ssh -T git@github.com
```

The first time, SSH asks whether to trust the host. Continue only if the fingerprint is `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`, as listed in [GitHub's SSH key fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints), then type `yes`. Expect `Hi <your-account>! You've successfully authenticated, but GitHub does not provide shell access.`

If the test hangs until it times out, the network is blocking SSH's usual port. GitHub also accepts SSH on port 443. Add these lines to `~/.ssh/config`, creating the file if it does not exist, and test again:

```text
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
```

Finally, point `origin` at your fork's SSH address:

```sh
git remote set-url origin git@github.com:<your-account>/culs-ti-git-practice.git
git remote -v
```

To clone a new copy over SSH, use the same address: `git clone git@github.com:<your-account>/culs-ti-git-practice.git`. `upstream` can stay on HTTPS, because pulling from a public repository needs no sign-in. From now on, `git push origin main` works without a browser.

# Git basics: Syncing your fork with the original repo

Your fork is `origin`: you push your work there. The original repository is `upstream`: you pull new labs and assignments from it, but never push to it.

Once, in your fork's working copy, add the original as `upstream`:

```sh
git remote add upstream https://github.com/pepe/culs-ti-git-practice.git
git remote -v
```

Expect `origin` pointing at your fork and `upstream` pointing at `pepe/culs-ti-git-practice`. You only do this once: running it again fails with `remote upstream already exists`.

Then, at the start of every class:

```sh
git checkout main
git pull --no-rebase --no-edit upstream main
git push origin main
```

`git pull` fetches the new commits from the original repository and merges them into your `main`. `--no-rebase` merges instead of rewriting commits you have already pushed, and `--no-edit` keeps the default merge message instead of opening an editor. `git push origin main` then updates your fork on GitHub.

That is a lot to type every class, so set up an alias once:

```sh
git config --global alias.sync '!git checkout main && git pull --no-rebase --no-edit upstream main && git push origin main'
```

Keep the single quotes: inside double quotes, Git Bash and zsh replace `!git` with your previous Git command. In Windows `cmd`, use double quotes instead. From then on, `git sync` updates both your working copy and your fork.

# Janet basics: a two-state DFA
[Be sure to check the official Janet documentation](https://janet-lang.org/docs/index.html)

![Dammit Janet](https://github.com/pepe/culs-ti-git-practice/blob/main/labs/janet-dfa/assets/dammit-janet.gif)

EIEC4E / INFOAN1 · Theoretical Informatics · Seminar after Lecture 7

Build a recogniser for binary strings with an even number of `1`s. This lab follows the lecture examples in order. Start in the Janet REPL, then apply the same ideas in [parity.janet](parity.janet).

## 1. Read and evaluate an expression

Run `janet` to open the REPL. Predict the result of `(+ 2 (* 3 4))`, then try it. In a call, the function comes first. In a script, use `print` to display a value.

## 2. Give the current state a name

```janet
(def start :even)
(var state start)
(set state :odd)
(= state :even)
```

Predict the result of the last line. `:even` and `:odd` are keywords used as state labels. Use `def` for the fixed start state, and `var` and `set` for the binding that changes as the input is read.

## 3. Look up one transition

```janet
(def sample-row {48 :even 49 :odd})
(get sample-row 49)
```

Predict the result. Now complete both rows of `transitions` in the starter file: a `0` preserves parity and a `1` flips it. Read `step` as a function from the current state and one byte to the next state. Its `if` reports a missing transition as invalid input.

## 4. Read the whole input

```janet
(each byte "01" (print byte))
```

Janet iterates over string bytes: ASCII `0` is `48` and ASCII `1` is `49`. The transition keys are numbers, not strings.

In `final-state`, start at `start`, use `each` to read the input, and use `set` and `step` to update the state. Return the final state. In `accepts?`, compare that final state with `:even`.

## 5. Predict, run, and commit

From the root of your fork's working copy:

```sh
janet labs/janet-dfa/parity.janet
```

The starter is deliberately incomplete. When your implementation is ready, predict and check:

| Input | Accepts? |
| --- | --- |
| `""` | `true` |
| `"0"` | `true` |
| `"1"` | `false` |
| `"101"` | `true` |
| `"1011"` | `false` |

Then temporarily add `(accepts? "10x")` just above the final `print` line and run again. Expect an invalid-input error. Remove the temporary line before committing. Explain why the empty word accepts, and why reaching `:even` partway through an input is insufficient.

Use the same Git loop: edit, inspect, stage, review, commit and push. On GitHub, open your commit and show your partner the completed transition table and the two functions.

## Janet assignment: solution notes and explanation

### 1. Read and evaluate an expression

The expression

```janet
(+ 2 (* 3 4))
```

returns `14`. Janet evaluates the multiplication first, then adds `2`.

### 2. Give the current state a name

After evaluating

```janet
(def start :even)
(var state start)
(set state :odd)
(= state :even)
```

the last expression returns `false`. The variable `state` was changed to `:odd`, so it is not equal to `:even`. The fixed starting state `start` remains `:even`.

### 3. Look up one transition

For the sample row

```janet
(def sample-row {48 :even 49 :odd})
(get sample-row 49)
```

the result is `:odd`, because the byte `49` represents the character `1`.

The completed transition table is:

| Current state | Read `0` (byte 48) | Read `1` (byte 49) |
| --- | --- | --- |
| `:even` | `:even` | `:odd` |
| `:odd` | `:odd` | `:even` |

Reading `0` preserves the current parity because it does not change the number of `1`s. Reading `1` flips the parity, so the automaton changes from `:even` to `:odd`, or from `:odd` to `:even`.

### 4. Read the whole input

Evaluating

```janet
(each byte "01" (print byte))
```

prints the byte values `48` and `49`, on separate lines. Janet iterates over the string's bytes; it does not pass the characters as the strings `"0"` and `"1"`.

The implementation in `parity.janet` uses `final-state` to start at `:even`, read each byte, and update the state with `step`. The function returns the state after the entire input has been read. `accepts?` returns `true` only when that final state is `:even`.

### 5. Completed implementation

The implementation in `labs/janet-dfa/parity.janet` is:

```janet
(def start :even)
(def transitions
  {:even {48 :even 49 :odd}
   :odd  {48 :odd  49 :even}})

(defn step [state byte]
  (def next-state (get (get transitions state) byte))
  (if (= next-state nil)
    (error "Invalid input byte or incomplete transition table")
    next-state))

(defn final-state [input]
  (var state start)
  (each byte input
    (set state (step state byte)))
  state)

(defn accepts? [input]
  (= (final-state input) :even))
```

### 6. Test results

The five required test cases in `parity.janet` are:

| Input | Number of `1`s | Expected result |
| --- | ---: | --- |
| `""` | 0 | `true` |
| `"0"` | 0 | `true` |
| `"1"` | 1 | `false` |
| `"101"` | 2 | `true` |
| `"1011"` | 3 | `false` |

The file contains assertions for all five cases and prints `All five DFA checks passed.` if they all succeed.

To check invalid input, temporarily add this expression before the final `print` line in `parity.janet`:

```janet
(accepts? "10x")
```

It should raise an invalid-input error. The character `x` has no entry in the transition table, because this recogniser accepts only binary input (`0` and `1`). Remove the temporary expression after this check; it is not part of the final test script.

### 7. Why the empty word is accepted

The empty word `""` contains zero `1`s. Zero is even, so the automaton starts in the accepting state `:even` and, because there are no input characters to process, it finishes in that same state. Therefore, the empty word is accepted.

### 8. Why the final state matters

It is not enough to reach `:even` at some point while reading the input. The automaton must be in `:even` **after the entire input has been processed**. For example, after reading `"10"`, the state is `:odd`; after reading the final `1` in `"101"`, it changes back to `:even`. A later `1` can flip the state again, so acceptance is decided only by the state after every character has been processed.
