# Source installation on Node 24

Use Node **24.22.1** and Yarn Classic **1.22.22**. `yarn.lock` is the canonical dependency lock. Install the committed manifest and matching lockfile together:

```sh
yarn install --frozen-lockfile --ignore-optional --ignore-scripts --non-interactive
yarn test
yarn audit
```

For production, add `--production=true` to the install command. Optional packages and lifecycle scripts are not needed. Keep private `config.js`, Mongo data, SMTP credentials, maintenance-state and logs outside Git. The source has no front-end compilation step. `yarn start` starts the real application, so do not use it as a build test with live SMTP/DB configuration.

## Dependency maintenance, 2026-12-08

The refreshed lockfile uses Express 4.22.3, body-parser 1.20.9, Nodemailer 10.6.4, Socket.IO 4.8.4, pinyin 4.0.0 and validator 13.15.35. MongoDB remains pinned at 7.7.0. Express stays on its existing major version; the patched transitive packages include proxy-addr 2.0.8, qs 6.16.2, engine.io 6.6.13 and socket.io-parser 4.2.7. The checked-in browser Socket.IO bundle is copied from the installed server package's `client-dist/socket.io.min.js` so the served client and server match.

The local SMTP verifier now imports validator directly. The unused upstream email-verify package previously brought its old Mocha/NYC testing dependencies into production. pinyin 4 removes the unused optional nodejieba dependency chain; its CommonJS function is imported through `.pinyin`. Both styles used by the generator matched the previous version for all 436 Chinese characters found in chinese-name 0.3.0 source. The existing generator still uses non-segmenting conversion.

Unused AVA, delay, lodash, pre-commit and the obsolete ESLint/Airbnb toolchain were removed. The current tests use Node's built-in assertions. No lint script used that toolchain; its old config was removed with it. Prettier and its configuration remain available. Dependency installation no longer installs the pre-commit hook; run `yarn test` explicitly before committing.

On 2026-12-08, the refreshed lockfile matched none of the vulnerable version ranges in the 147 then-open Dependabot alerts: 92 were eliminated by removing dependencies and 55 by upgrading retained dependencies. Yarn's advisory audit reported zero known vulnerabilities across the resulting dependency tree. These results describe the lockfile at that time, not a guarantee against future advisories.

All 61 cases passed on Node 24.22.1 on macOS and in the candidate Linux image. The Linux run used network-none isolation and the real kernel flock. The offline application suites exercise API input limits, full-address SVG exports, masked realtime events, durable quotas/pacing, SMTP outcomes and MongoDB driver behavior. The dependency compatibility suite also exercises the actual Socket.IO server and browser bundle over loopback, real Nodemailer stream composition without SMTP, and synthetic address generation. No production config, real database or real email is used by these suites. The Linux kernel locking and live delivery checks remain separate deployment validation.

## Production deployment boundary

These source changes do not update a running container. The earlier retained-runtime and MongoDB migration recipes are historical baselines; rebuilding them alone will not apply the new verifier, pinyin import and browser bundle together. Use the dedicated [dependency upgrade recipe](../ops/runtime/Dockerfile.dependency-upgrade) with the verified current private application image as `SOURCE_IMAGE`, from the repository root:

```sh
docker build --pull=false -f ops/runtime/Dockerfile.dependency-upgrade \
  --build-arg SOURCE_IMAGE=YOUR_VERIFIED_CURRENT_PRIVATE_IMAGE \
  -t archive-local/emailtrek-dependencies:reviewed .
```

The recipe installs frozen production dependencies, replaces the two adapted runtime modules and the browser bundle, and retains the base image's process manager and runtime configuration. Its Dockerfile-specific ignore file restricts the context to these reviewed files. The base and resulting images can contain historical private configuration: keep them private.

Before switching production, verify the current image/source revision and reconcile any bind mounts overriding the changed files. Preserve private configuration, all database volumes, persistent quotas, SMTP budget state, and the automatic-send-off setting. Run Linux offline fixtures against the candidate image; then replace only the application container and verify its installed versions, source hashes, public pages, Socket.IO events and SVG export. Keep the prior image and source files for application rollback without restoring old database or quota state. Record the verified production revision after deployment. No production deployment is asserted by the source or lockfile audit above.
