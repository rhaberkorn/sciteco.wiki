If your question is not listed here, you can also ask it [under "Discussions"](https://github.com/rhaberkorn/sciteco/discussions/categories/q-a) or on the [IRC channel](https://web.libera.chat/#sciteco).

# How to disable line numbers in the left margin?

Line numbers are disabled by default (ie. if there is no profile or when starting with `--no-profile`).
If you have a `~/.teco_ini` based on the included [sample.teco_ini](https://github.com/rhaberkorn/sciteco/blob/master/sample.teco_ini), comment out or delete the following block ([line 24](https://github.com/rhaberkorn/sciteco/blob/d556aee67e615b48c25861741d28d103109235e3/sample.teco_ini#L24)):

```
    ! Set up margins !
    [_:M[lexer.test.woman]]_"F
      33ESTEXTWIDTH$9$U.w
      5*Q.w,0ESSETMARGINWIDTHN$$$
      Q.w,2ESSETMARGINWIDTHN$$$
    '
```

# Editing files with very long lines is slow!?

By default, Scintilla [caches the layout](https://scintilla.org/ScintillaDoc.html#SCI_SETLAYOUTCACHE) only of the current line.
This is very inefficient if a line is on the screen that has a very costly layout calculation, e.g. an excessively long line.
You can work around this issue by caching the entire document's layout and enabling threading by adding the following to the ED-hook under the `!add!` label in `~/.teco_ini` (for instance after [line 15](https://github.com/rhaberkorn/sciteco/blob/fb0d60c891b695a207cc2ac7055b8e2bd30dc9d0/sample.teco_ini#L15) in `sample.teco_ini`):

```
3@ES/SETLAYOUTCACHE//$
1000@ES/SETLAYOUTTHREADS//$
```

Also, make sure that your binary is built with Link-Time Optimizations (`-O3 -flto`).
This is already the case for most regular releases and [nightly builds](https://github.com/rhaberkorn/sciteco/releases/tag/nightly).