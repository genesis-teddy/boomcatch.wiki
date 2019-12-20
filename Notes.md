Welcome to the boomcatch wiki!

2019-12-20: In [55b02e](https://github.com/genesis-teddy/boomcatch/commit/55b02ef8270e17e2be658e16d42acd30859b9f8d), we apply a fix to remove URI decoding on the post body submitted by boomerang. I found out that a similar fix has been applied in [e2ffa](https://github.com/derekshull/boomcatch/commit/e2ffabbf7ff4d899532067955d7368019ea4ddc2), another fork, July 2018.

Without this fix, you have what seems to be an unnecessary URI decode, and breaks the post body (`state.body`), which `normalise.js:normaliseRestimingData()` gets as `data`. We see a truncated value for `data.restiming`, which fails to parse as a JSON in line 214.

