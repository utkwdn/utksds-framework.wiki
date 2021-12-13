We've built the theme to use a few classes are deprecated and some have had their functionality changed. How this affects our theme/framework is mostly around these points:

- `sr-only` is now `visually-hidden`. This will affect a lot of things, like the 'skip to content' button.
- Everything imediatly within `.row` will get `width: 100%` applied. This means we'll have to be particularly careful to set widths on all elements within.
- Rows now have a gutter utility. Similar to `m-0` or `m-5` affecting the margins, there is now a "g" utility for gutters. So `g-0` through `g-5` classes set the gutters. They have deprecated `no-gutters` and in its place there is `g-0`.
- "L" no longer stands for left, and "R" no longer stands for right. Bootstrap 5 uses "E" and "S". So `ml-4` would give a margin-left of four, now it must be `ms-4`.

The biggest issue though is JavaScript. The left rail navigation is something we wrote and it uses JQuery. Bootstrap 5 does not require JQuery. We can of course continue including JQuery, but it would be nice to be dependent on one less library. So the left rail navigation will need to be re-written in vanilla JavaScript.

[Migration Helper](https://getbootstrap.com/docs/5.0/migration/#helpers)