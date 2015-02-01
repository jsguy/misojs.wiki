There are several ways you can write your app and miso is not opinionated about how you go about this so it is important that you choose a pattern that suits your needs. Below are a few suggested patterns to follow when developing apps.

**Note:** miso is a "hybrid SPA", which means that whilst being a single page app, it will load the fully rendered HTML from any URL, whilst also functioning as an SPA.

## Single url mvc

In this pattern everything that your mvc needs to do is done on a single url for all the associated actions. The advantage for this style of development is that you have everything in one mvc container, and you don't need to map any routes - of course the downside being that there are no routes for the user to bookmark. This is pattern works well for smaller entities where there are not too many interactions that the user can do.

TODO: Example - use "todo" as example, but more minimalistic.

## Multi url mvc

In this pattern we expose multiple mvc routes that in turn translate to multiple URLs. This is useful for splitting up your app, and ensuring each mvc has its own sets of concerns.

TODO: Example - use "user" as example, but more minimalistic.