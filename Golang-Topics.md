### Make table driven tests faster

Table driven tests with Convey blocks nested in for loops make tests super slow. Most of the overhead comes from `Convey` function. In GoConvey,

```
Convey("...", func() {
    Convey("A", func() {...})
    ... 999 Conveys ...
})
```

"A" will be called at least 1000 times (depending on whether a block has nested Conveys in it) although it's only executed {number of leaf-Conveys in it} times. So, Convey function is called 1000^2 times in total. You can see how slow it is in #467.

The purpose of BDD is to specify the correct behavior of the program with explanatory sentences and simple assertions in fine-grained manner, while that of a table driven test is to provide sufficient coverage with low effort. Therefore, it makes sense to sacrifice debug-ability and clearity in table driven test as long as there's some explanatory tests like in core package.

What we need to do is that change the following code

```
Convey("...", func() {
    for _, testCase := range testCases {
        Convey("...", func() {
            So(...)
        })
    }
})
```

to

```
Convey("...", FailureContinues, func() {
    for _, testCase := range testCases {
        So(...)
    }
})
```

The worst drawback is that it can be very difficult to find a test case which failed. If GoConvey supported something like `So(...).OnFailure(func() { fmt.Println("hogehoge") })`, it wouldn't be a problem.

After doing this, all tests should be executed less than one seconds (it takes 2.6 sec in my environment now). If it became difficult to maintain test fast, we should probably split up the repository to per-package repositories. In most cases, running GoConvey under the specific package while development works. We can perform thorough tests before we push a PR. However, modifying bql package is currently pretty stressful (it's a lot better than Sedue, though, whose tests take over 30 min!).