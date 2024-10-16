If your question is not listed here, you can also ask it [under "Discussions"](https://github.com/rhaberkorn/sciteco/discussions/categories/q-a).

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
