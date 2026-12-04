# Changelog

### Chores
- Pin GitHub Actions in CI workflows to exact release tag commit SHAs with inline tag comments for Dependabot SemVer support.


arena-py notable changes. Started 2021-02-19 (version 0.1.12).

### Features

## [1.7.0](https://github.com/arenaxr/arena-py/compare/v1.6.0...v1.7.0) (2026-12-04)


### Features

* **chat:** add Scene.send_chat and cover the chat receive path ([c6be69a](https://github.com/arenaxr/arena-py/commit/c6be69ace6e063cffc093c34342d94251d62d614))
* **chat:** add Scene.send_chat and cover the chat receive path ([fa4d0e3](https://github.com/arenaxr/arena-py/commit/fa4d0e311fcbdad621e7b8bcc906d328c8781f53)), closes [#212](https://github.com/arenaxr/arena-py/issues/212)
* **ci:** align action commit SHAs to exact release tags for Dependabot SemVer support ([03fde52](https://github.com/arenaxr/arena-py/commit/03fde524b7022f0ca602b425b923fa18be466b7a))
* **ci:** configure dependabot, pin workflow actions to SHAs, and add agent/contributing docs ([928b8a9](https://github.com/arenaxr/arena-py/commit/928b8a966f972f6b9cae15ee19eb6758c8ee19c6))
* **deprecation:** warn on dict-style access to deprecated keys ([c2c9ead](https://github.com/arenaxr/arena-py/commit/c2c9ead0ecc08e602cedf29d6965231122fbf60e))
* **deprecation:** warn on dict-style access to deprecated keys ([c7b8465](https://github.com/arenaxr/arena-py/commit/c7b8465faf186626e6399f6b0745331e4e5564be)), closes [#200](https://github.com/arenaxr/arena-py/issues/200)
* **events:** pass the resolved scene object to evt_handler as event.object ([6cbed8e](https://github.com/arenaxr/arena-py/commit/6cbed8e99ca259222d8014043575dda06a931d01))
* **events:** pass the resolved scene object to evt_handler as event.object ([171cf1b](https://github.com/arenaxr/arena-py/commit/171cf1b09ac0b277e96ca4f695c74aadfb48f780)), closes [#163](https://github.com/arenaxr/arena-py/issues/163)


### Bug Fixes

* **camera:** always call Object.__init__, whatever the pose ([9122af1](https://github.com/arenaxr/arena-py/commit/9122af1fcad51cfc67f8ddf8c0bbfd9a2a13866f)), closes [#254](https://github.com/arenaxr/arena-py/issues/254)
* **camera:** keep the hand callbacks off the wire too ([3e3dbac](https://github.com/arenaxr/arena-py/commit/3e3dbac893e9e29ebafce9e838f91479fd41ffcc))
* **chat:** stop chat self-echo from looping and validate send_chat input ([be9181a](https://github.com/arenaxr/arena-py/commit/be9181a5abed3f853b2c010180b144a11c32364b)), closes [#212](https://github.com/arenaxr/arena-py/issues/212)
* **deprecation:** decide deprecated keys by MRO and by accessor ([f0eb781](https://github.com/arenaxr/arena-py/commit/f0eb78127a4368807e4599bb543a38f327182a70))
* **deprecation:** reach only deprecated keys with dict-style access ([21a7a3e](https://github.com/arenaxr/arena-py/commit/21a7a3e0c580d1830e021d2c6dfd5406bbc9fd17))
* **events:** close the two paths that put event.object on the wire ([32c4cd5](https://github.com/arenaxr/arena-py/commit/32c4cd54b7b4fa01ca08fbbc8e112ef1085c1bb0))
* **events:** reject a sender-supplied object on inbound events ([c29f87c](https://github.com/arenaxr/arena-py/commit/c29f87c994f26bba59d5cc5dcbb173e1b4e1b1d1)), closes [#163](https://github.com/arenaxr/arena-py/issues/163)
* **events:** reject an Arena Object stored in event data ([09bc9e7](https://github.com/arenaxr/arena-py/commit/09bc9e77735dda2eadfd47d38e7fcf8306210fa0)), closes [#249](https://github.com/arenaxr/arena-py/issues/249)
* **examples:** guard the chat example against an explicit null, not just a missing key ([b800537](https://github.com/arenaxr/arena-py/commit/b8005377d74643f2b1a66c110d36c807bbaef7ad))
* **examples:** guard the chat example's text read like its dn read ([1b0f5a1](https://github.com/arenaxr/arena-py/commit/1b0f5a1e6f10526963bcef0b4efccf63a51aa4df))
* **examples:** read the chat display name only when the sender sent one ([785963a](https://github.com/arenaxr/arena-py/commit/785963a0496c9e1bd9a8f6813173f54ef837dae7))
* keep the receive loop alive and reject inbound handler fields ([3ea7f1f](https://github.com/arenaxr/arena-py/commit/3ea7f1fb23fe4f2495124fdf72cfd9db9c0aa533))
* make test suite pass without a broker and add CI ([c216b3c](https://github.com/arenaxr/arena-py/commit/c216b3cfbc63b90ef05830b84f8eb1e014bd000e))
* make test suite pass without a broker and add CI ([8ee826b](https://github.com/arenaxr/arena-py/commit/8ee826bef7a85db158b2c5371fdccbcf48d22d9a))
* **objects:** keep camera/hands back-references out of json() ([b64573a](https://github.com/arenaxr/arena-py/commit/b64573a896eb15b6383d1c739352be6f55c47072)), closes [#255](https://github.com/arenaxr/arena-py/issues/255)
* **objects:** make dict-style writes work on an Object ([31f6f2a](https://github.com/arenaxr/arena-py/commit/31f6f2a325e7656f2a7c195d26b8e82b8d92b470)), closes [#251](https://github.com/arenaxr/arena-py/issues/251)
* **objects:** only index scene objects when reaping descendants ([7340e5d](https://github.com/arenaxr/arena-py/commit/7340e5da5b9e6fd94847aaa62ef2b40395203cae))
* **objects:** reap orphaned descendants when an object is deleted ([e7952ee](https://github.com/arenaxr/arena-py/commit/e7952ee34c9fcac6618201c186c88e209ef7741e))
* **objects:** reap orphaned descendants when an object is deleted ([76114f9](https://github.com/arenaxr/arena-py/commit/76114f93c5277c528d722b4bc2d761355fdf5b7e))
* **objects:** reject non-callable evt_handler and update_handler ([b0a8405](https://github.com/arenaxr/arena-py/commit/b0a8405fbd130165140ae42986364e64e0494a5a))
* **objects:** return an object to public when private_userid is cleared ([0501b74](https://github.com/arenaxr/arena-py/commit/0501b7413b6f3eaf9317a79acb654e39bf4deac0)), closes [#258](https://github.com/arenaxr/arena-py/issues/258)
* **program-info:** base the published-message rate on the published counter ([ed43392](https://github.com/arenaxr/arena-py/commit/ed4339238bc77239ff5fe9979632a47d364dbd11))
* **program-info:** emit run-info timestamps as UTC millis with a Zulu suffix ([50ac581](https://github.com/arenaxr/arena-py/commit/50ac5819fd707d818b3f1187e6576c909b99de64))
* **program-info:** emit run-info timestamps as UTC millis with a Zulu suffix ([5de9801](https://github.com/arenaxr/arena-py/commit/5de980161b2f76836254a95bd8416618624eabcc)), closes [#252](https://github.com/arenaxr/arena-py/issues/252)
* reject an Arena Object in event data, and make dict-style writes work on an Object ([e3facdf](https://github.com/arenaxr/arena-py/commit/e3facdf2a52e9b01b24751d53d0c6e37958b0408))
* repair invalid YAML in publish-to-test-pypi workflow ([0f91759](https://github.com/arenaxr/arena-py/commit/0f917591a112c5c2029056bcffd211b77c88a73f))
* repair invalid YAML in publish-to-test-pypi workflow ([c11c44e](https://github.com/arenaxr/arena-py/commit/c11c44e4b9793cf1039b169f6bde10761917e22a))
* **scene:** clear delta shadow state and private index on delete ([0c7faf0](https://github.com/arenaxr/arena-py/commit/0c7faf0086a260a345729278353a40c3a31fa4de))
* **scene:** keep the receive loop alive when a chat handler raises ([bdddee8](https://github.com/arenaxr/arena-py/commit/bdddee896cf4c66470cb0bf0884443b7545c77d2)), closes [#257](https://github.com/arenaxr/arena-py/issues/257)
* **scene:** report a payload whose decode raised instead of UnboundLocalError ([527f23f](https://github.com/arenaxr/arena-py/commit/527f23f0035d98a0823f53445d30765275c68d31))
* **scene:** select the private topic independent of the publish-rights pre-check ([ccf30eb](https://github.com/arenaxr/arena-py/commit/ccf30eb39a7fbd3aaab4988cff5193e623a6ea24))
* **scene:** select the private topic independent of the publish-rights pre-check ([76b85cc](https://github.com/arenaxr/arena-py/commit/76b85cc448d35d16be2076d0e34fd7e2e2cfb555)), closes [#258](https://github.com/arenaxr/arena-py/issues/258)
* **scene:** skip an inbound payload that is not a JSON object ([6f33b8e](https://github.com/arenaxr/arena-py/commit/6f33b8ea2828d2b3cb165c8f852bcb1cfb025dfe)), closes [#257](https://github.com/arenaxr/arena-py/issues/257)
* three small object-model and telemetry fixes ([1db4cc0](https://github.com/arenaxr/arena-py/commit/1db4cc03f26301eb45702e38921fdfcd4f79fd56))


### Documentation

* add caution against BREAKING CHANGE in commits/PRs ([337295d](https://github.com/arenaxr/arena-py/commit/337295d1e994aff733c8f54fae3558a0f0a32ee6))
* add CLAUDE.md pointing to AGENTS.md ([7dc4f4f](https://github.com/arenaxr/arena-py/commit/7dc4f4ffa4f13e99c64cb225695b80a188a788ee))
* clarify #NN notation in CONTRIBUTING.md ([456de5c](https://github.com/arenaxr/arena-py/commit/456de5ceba0f487ef90bc15006ac0a3b6eb36f87))
* document how to run the offline test suite ([a0f33aa](https://github.com/arenaxr/arena-py/commit/a0f33aaab71e072fd44bdaa722eb6fc9c7eecad4))
* document how to run the offline test suite ([1a402ff](https://github.com/arenaxr/arena-py/commit/1a402ffa87159fc7b2f6c8bb619f92be1ee34bef))
* **events:** use evt.object in examples that looked their target up ([47c0717](https://github.com/arenaxr/arena-py/commit/47c071776aa2547ce36df5451a94f608b7217c63))
* **mqtt:** add the program path to the missing-self-filter list ([07a712f](https://github.com/arenaxr/arena-py/commit/07a712fc92301326990fbbcf2b0e8d54b377bc1c))
* **mqtt:** correct the on_message_private self-reflection comment ([83c6c7d](https://github.com/arenaxr/arena-py/commit/83c6c7d0665dd26b60687030fab053763ceb5b4d))
* no emoji in docs, comments, commits, or PR text ([180d713](https://github.com/arenaxr/arena-py/commit/180d71357f391ddf5ab4a95954108567f4d8d38e))
* **test:** narrow the back-reference claim to plain objects ([cc59663](https://github.com/arenaxr/arena-py/commit/cc59663278211b8c415aec8a0483972abe57aefc))
* **tests:** fix the single-test command and the harness snippet ([8f5375e](https://github.com/arenaxr/arena-py/commit/8f5375e5ffe737b1f4d12c2524881fae3c54688b))
* **tests:** put the injection-harness rules where the docs point ([1fcc0d9](https://github.com/arenaxr/arena-py/commit/1fcc0d958e75847ea80c6416ee27128aab4fb2bf))
* **tests:** put the injection-harness rules where the docs point ([ed11c82](https://github.com/arenaxr/arena-py/commit/ed11c8291197182619cfc4742ae3d7ff9f0026bc))
* **tests:** quote the error the chat construction guard actually sees ([f4585c4](https://github.com/arenaxr/arena-py/commit/f4585c4ad1e4fe39aaae2df103145812d45af3bb))
* title dependency rollups fix(deps) so they get released ([5ebfe71](https://github.com/arenaxr/arena-py/commit/5ebfe714be1f93310d877e450f72034810b5a7df))
* **utils:** attribute gt-sync to the envelope timestamp, not run-info ([4d9242c](https://github.com/arenaxr/arena-py/commit/4d9242c39c30821fa40eb00281c841a10fd62284))

## [1.6.0](https://github.com/arenaxr/arena-py/compare/v1.5.0...v1.6.0) (2026-07-08)


### Features

* diff update msgs for deltas only ([d460a08](https://github.com/arenaxr/arena-py/commit/d460a082a86cfe162acec3661f698929bc90300d))
* diff update msgs for deltas only ([23bd8ca](https://github.com/arenaxr/arena-py/commit/23bd8ca4b98daf5c9c09157846e5ede57a85c285))


### Bug Fixes

* **auth:** fix cookie overwrite, inverted error check, and scope consistency ([5b31999](https://github.com/arenaxr/arena-py/commit/5b31999fdeb45f75da832e1e2171deff18cb596a))
* pre-probe MQTT port for clear error on blocked networks ([#107](https://github.com/arenaxr/arena-py/issues/107)) ([109571b](https://github.com/arenaxr/arena-py/commit/109571baa103b56de15565cc4310e96236f5545e))
* preserve object_type in delta-compressed updates ([bc7d169](https://github.com/arenaxr/arena-py/commit/bc7d169c32846fb10374d4f45815c166a74702fc))
* restore error/event output in ArenaTelemetry stub ([886998c](https://github.com/arenaxr/arena-py/commit/886998c50fbe9fd986dc994f921d9b1cafd46c6a))
* silence noisy span tracing and print warnings directly ([b3d61f6](https://github.com/arenaxr/arena-py/commit/b3d61f659e48f0950bf88e30fc588b17a34fc44c))
* update_attributes deleted-before-read for persist/ttl/private ([27888c4](https://github.com/arenaxr/arena-py/commit/27888c46d35370381a4844081aae3cb1a6d745c6))


### Documentation

* add AGENTS.md as documentation index for agents and humans ([d0bc6dc](https://github.com/arenaxr/arena-py/commit/d0bc6dcc684f8fcbf19fe9255144ea440a681469))
* added requirements.md for maintainers ([e95bb24](https://github.com/arenaxr/arena-py/commit/e95bb24070b6473b741a3f800ea22a50e7e3d9de))
* include code style/messaging guides ([39ace2d](https://github.com/arenaxr/arena-py/commit/39ace2dc9e93ede2f014db50acfff8d13f7ca6a5))
* keep full path links for pypi ([c87b39d](https://github.com/arenaxr/arena-py/commit/c87b39d4cb4f48d168c7e16458ec15f62a6f4667))
* modernize contributing for agents ([b15223a](https://github.com/arenaxr/arena-py/commit/b15223aa0b6deae3ed9cecbe1b51029a91f9b66a))

## [1.5.0](https://github.com/arenaxr/arena-py/compare/v1.4.1...v1.5.0) (2026-02-25)


### Features

* **version, settings:** add pypi version check, centralize user settings ([92f19c4](https://github.com/arenaxr/arena-py/commit/92f19c421d2c442afbff545fcdef9b3a56df0c24))


### Bug Fixes

* **auth:** ensure manual mqtt token uses local .gitignore, closes [#127](https://github.com/arenaxr/arena-py/issues/127) ([274f1d0](https://github.com/arenaxr/arena-py/commit/274f1d03393a01a8568e324e67ec3dfdf036ab25))
* **deprecated:** include deprecated warnings for impulse/dynamic/static body ([1ffec94](https://github.com/arenaxr/arena-py/commit/1ffec94f2e58832c34e10049f9c7c83077103099))
* **deprecated:** include shell deprecated classes for backward-compatibility ([1f30444](https://github.com/arenaxr/arena-py/commit/1f3044418ecaa4500a19c8ed38f1790dfee72696))
* **deprecated:** rm Deprecated package with custom [@deprecated](https://github.com/deprecated) decorator ([44cd183](https://github.com/arenaxr/arena-py/commit/44cd183fbf92a955c97894ae18827d29d17b652e))
* **device:** fixed topic setting failure for Device() ([5c670c9](https://github.com/arenaxr/arena-py/commit/5c670c9b8d9b82bbd7f3f75ddac1bc35cb987bbe))
* **device:** include missing device class in testing mock framework ([ef044e2](https://github.com/arenaxr/arena-py/commit/ef044e2a7d6445c9c8bc077c9a0cdd872c5caab0))
* patch at module level before exec ([6b0ad06](https://github.com/arenaxr/arena-py/commit/6b0ad0657aca71c7947526f28cee536101f6c61c))
* **position/rotation/scale:** fix invalid int-&gt;float attr crash, add tests, closes [#224](https://github.com/arenaxr/arena-py/issues/224), [#208](https://github.com/arenaxr/arena-py/issues/208) ([18b40fe](https://github.com/arenaxr/arena-py/commit/18b40fe7df27ebaac2da9603fc38fa429ce5f7ee))
* require python 3.11 for UTC usage ([5847d5b](https://github.com/arenaxr/arena-py/commit/5847d5b2f2af714f436415c0b8e9243f86d6ea29))
* **tests:** add venv for example tests, doc test process ([cf90a02](https://github.com/arenaxr/arena-py/commit/cf90a024d86ea27ea5178bd49a2456b55c8e3dba))
* utcnow deprecation ([48a9322](https://github.com/arenaxr/arena-py/commit/48a932229d58bbe7c9658896e06212b573cace54))
* **version:** keep persistant warning when alternate version is known ([1faa11c](https://github.com/arenaxr/arena-py/commit/1faa11cdda391812e3b2353a034c498e4bc1929a))

## [1.4.1](https://github.com/arenaxr/arena-py/compare/v1.4.0...v1.4.1) (2025-10-06)


### Bug Fixes

* don't clobber b and g values for color ([854d851](https://github.com/arenaxr/arena-py/commit/854d851f24935ff747ad12c4969283e8e46f561d))
* **telemetry:** remove opentelemetry and create ArenaTelemetry stub ([1983d7e](https://github.com/arenaxr/arena-py/commit/1983d7ec9df7a3b525247b654c5fd953fe8c59f3))

## [1.4.0](https://github.com/arenaxr/arena-py/compare/v1.3.0...v1.4.0) (2025-08-20)


### Features

* **physx:** Update physics system to PhysX ([e096289](https://github.com/arenaxr/arena-py/commit/e0962895fd05176b159ea118e668cf160462e938))


### Bug Fixes

* allow .local host addresses to ignore certificate verification ([b974079](https://github.com/arenaxr/arena-py/commit/b974079f07fa317b1212830529978042fe094965))
* **auth:** add parse check of google auth flow callback + token exchange ([94de03a](https://github.com/arenaxr/arena-py/commit/94de03a1df1026afb08b57f8164ff4667809fcb5))
* **auth:** deprecate google_auth library dependancy ([db1a61f](https://github.com/arenaxr/arena-py/commit/db1a61f536db85738cf02ae43b0d5b83a94d5e63))
* **auth:** deprecate requests package depandancy ([ce43fc8](https://github.com/arenaxr/arena-py/commit/ce43fc80c1d5d3969ae8cca8bbca4db858db546c))
* **auth:** improve headless environment auto-detection ([9e6720c](https://github.com/arenaxr/arena-py/commit/9e6720cb428577810b0ebc0f3af7ae5eb3fdaf7b))
* **auth:** remove dependancy on google auth jwt package ([6551626](https://github.com/arenaxr/arena-py/commit/6551626b52f063ddfa5549d5080abcace6a89612))
* **auth:** remove dependancy on PyJWT package ([b800e42](https://github.com/arenaxr/arena-py/commit/b800e42be3e73b6eaff0d0811355a9674fd7b41a))
* calibrate typo ([23c41af](https://github.com/arenaxr/arena-py/commit/23c41afd2336651660858f02b685135c531b1768))
* color inputs, remove dep on webcolors ([def2037](https://github.com/arenaxr/arena-py/commit/def203718ff2d4b6da5af169d4518086133fc6eb))
* **color:** remove dependency on webcolors package ([c6498ae](https://github.com/arenaxr/arena-py/commit/c6498ae49d19b5f8d5ed22c0a3883a28df8e326b))
* **mqtt:** upgrade to paho-mqtt callback version 2 ([1bb8925](https://github.com/arenaxr/arena-py/commit/1bb89253e761672d8b63d959812d8a78e1650d18))
* remove depcreated license classifer from package ([c47fc9e](https://github.com/arenaxr/arena-py/commit/c47fc9e61da54446ea8c893ffd6f999ab6b68795))
* removed unnecessary logging of token ([fb78b58](https://github.com/arenaxr/arena-py/commit/fb78b58ce6a2d6519be981c79a5024d74e48d316))
* upgrade paho-mqtt, deprecate unused aiohttp ([83d149d](https://github.com/arenaxr/arena-py/commit/83d149d7fab094037534605a9b3ad1c17fdbc28a))

## [1.3.0](https://github.com/arenaxr/arena-py/compare/v1.2.0...v1.3.0) (2025-02-13)


### Features

* **model-container:** add model-container attribute ([5ac7524](https://github.com/arenaxr/arena-py/commit/5ac75249b18b591230dfd8f4de5bb71113a27764))

## [1.2.0](https://github.com/arenaxr/arena-py/compare/v1.1.0...v1.2.0) (2025-02-12)


### Features

* add chat message msg handler ([5c73aef](https://github.com/arenaxr/arena-py/commit/5c73aefef9af7a4f409449c6ddeb71692f9c731a))


### Bug Fixes

* align euler-to-quat per threejs ([254fb38](https://github.com/arenaxr/arena-py/commit/254fb387c6274c265f33f04fe8e9499887005d7c))
* incoming msg processing halts ([05aa859](https://github.com/arenaxr/arena-py/commit/05aa85907bcc56a8a4a68bc50ddcdf5ac6b0db30))

## [1.1.0](https://github.com/arenaxr/arena-py/compare/v1.0.2...v1.1.0) (2025-02-07)


### Features

* add delete_program to scene ([87d56de](https://github.com/arenaxr/arena-py/commit/87d56de73b46a8a0a7f96ded1ce9a0863eb2d39f))
* add scene programs state manager ([5e97bee](https://github.com/arenaxr/arena-py/commit/5e97bee204e0d782deddaf325ef8f34e840048ab))
* **auth:** include optional environment host perms request ([29650de](https://github.com/arenaxr/arena-py/commit/29650dea6850f24eda95f41f326fc9156f90cd95))
* **filestore:** add store upload api ([#211](https://github.com/arenaxr/arena-py/issues/211)) ([5fb1b50](https://github.com/arenaxr/arena-py/commit/5fb1b50c406beb87346a9a9af47f4f2ecc0f2252))


### Bug Fixes

* add error logging when outgoing payload rotation isn't quaternion ([fe69c38](https://github.com/arenaxr/arena-py/commit/fe69c384582e62b27bce65636d164ddd36ba353d))
* check invalid objs and attrs types ([891853b](https://github.com/arenaxr/arena-py/commit/891853b17afb26c2cbdd20e4727d175340bd0a6e))
* **data:** do not parse null attributes in messages ([8c7bf62](https://github.com/arenaxr/arena-py/commit/8c7bf62e8da6492997860ead55e39e8d2a3fb5cb))
* handle "x y z" strs from animation props ([7368df8](https://github.com/arenaxr/arena-py/commit/7368df853cec25111d44ace8d43a23819991f6d1))
* handle tuple of ints for Color ([4b2e365](https://github.com/arenaxr/arena-py/commit/4b2e3651caad2b91ba844f90689cd879551a90e8))
* handling of kwargs in update_attributes ([2e6d309](https://github.com/arenaxr/arena-py/commit/2e6d309adafb2fbc84fec6235ab10c552ebea74c))
* minor fix to delete program ([b34e089](https://github.com/arenaxr/arena-py/commit/b34e089feb85b7dc62b73a5a58357e6b9b7e7600))
* missing commas ([5fbb229](https://github.com/arenaxr/arena-py/commit/5fbb229efc232d48a9de6e2dbb7e02256df626f5))
* move no-animations check into run_animations ([810b1eb](https://github.com/arenaxr/arena-py/commit/810b1eb7a6f9e56691cc0b2ee24e715f56d5a6b7))
* **mqtt:** deprecate scene.root_topic for scene.topicParams ([e106f80](https://github.com/arenaxr/arena-py/commit/e106f80f133d488e82e620c8f3406fb2b2fe2ccf))
* publish program object to program scene topic ([2c5b411](https://github.com/arenaxr/arena-py/commit/2c5b41153e3160eb7293c9263a84f845b740f22f))
* remove empty animations run ([afc2f1b](https://github.com/arenaxr/arena-py/commit/afc2f1b4b408b66108d423d0cc4f905c04fa4f81))
* remove unused dynamic import for typecheck ([18b27ec](https://github.com/arenaxr/arena-py/commit/18b27ec68ec1d6e9490bcec8cefb5df74c5e8995))
* super() with updated values for Color ([ba1bce7](https://github.com/arenaxr/arena-py/commit/ba1bce7fe50254ea9c0560f89fabb3e0903908e9))

## [1.0.2](https://github.com/arenaxr/arena-py/compare/v1.0.1...v1.0.2) (2024-11-12)


### Bug Fixes

* set correct self-ignore topic ([00c38d5](https://github.com/arenaxr/arena-py/commit/00c38d5fdecfdd448d1d96878a2f903fc7f569d5))

## [1.0.1](https://github.com/arenaxr/arena-py/compare/v1.0.0...v1.0.1) (2024-11-08)


### Bug Fixes

* **submodel-parent:** add component submodel-parent ([7c9ad7c](https://github.com/arenaxr/arena-py/commit/7c9ad7c1b5360b3315017d1c2e2f0eee09190e1d))

## [1.0.0](https://github.com/arenaxr/arena-py/compare/v0.11.2...v1.0.0) (2024-11-07)


### ⚠ BREAKING CHANGES

* Refactored topic structure for more granular flow and access ([#191](https://github.com/arenaxr/arena-py/issues/191))

### Features

* Refactored topic structure for more granular flow and access ([#191](https://github.com/arenaxr/arena-py/issues/191)) ([1413e9f](https://github.com/arenaxr/arena-py/commit/1413e9fe422dcf6863abe92019d62c6ca43e834e))


### Bug Fixes

* **auth:** add/refactor request for user_id from account in token repsonse ([2b23174](https://github.com/arenaxr/arena-py/commit/2b231741fe612cf1f14e854c8e36e7475168a6c0))
* **color:** ensure color=str assignment publishes correctly ([e335b4f](https://github.com/arenaxr/arena-py/commit/e335b4f8da1461936b730f47c6b68dfa9b9b2b6b))
* **color:** fixed color.hex() reference uninitialized ([5ab2148](https://github.com/arenaxr/arena-py/commit/5ab21487c64ecae1d80b0a7e8f631e79eca54d35))
* **mqtt:** add deprecation warnings for data attribute get/set ([b123d1b](https://github.com/arenaxr/arena-py/commit/b123d1b3bb692c506a4b018b485b0d13087e3104))
* **mqtt:** add logging for SUBACK errors ([47c04ae](https://github.com/arenaxr/arena-py/commit/47c04aedef93e17ef38fb551059d0f1b17237dfc))
* **mqtt:** require userClient in topic for all scene messages ([#201](https://github.com/arenaxr/arena-py/issues/201)) ([9f8765d](https://github.com/arenaxr/arena-py/commit/9f8765d72bf4beee8f2fb616c240a961dad6857e))
* **position:** remove duplicate getter ([04db8b0](https://github.com/arenaxr/arena-py/commit/04db8b02854a0903cf6bc81db28221e5f4d9e5cb))
* **rotation, scale:** raise out of range error when needed ([5ab005c](https://github.com/arenaxr/arena-py/commit/5ab005c248d88c4ae96bad4c86976e7cb7154b8d))
* swapped creator and builder arms ([5a9e2d3](https://github.com/arenaxr/arena-py/commit/5a9e2d358c3156ec85acdc3c4dffe75525435c50))


### Documentation

* add deprecated docstring attributes and highlight ([1f627c8](https://github.com/arenaxr/arena-py/commit/1f627c8a4a4840896e3dc978f9261baa3bbd85c3))

## [0.11.2](https://github.com/arenaxr/arena-py/compare/v0.11.1...v0.11.2) (2024-09-25)


### Bug Fixes

* **auth:** handle cases of missing google refresh token ([7c28970](https://github.com/arenaxr/arena-py/commit/7c289702d944cf46b04cca60aad0c72c8687ae01))

## [0.11.1](https://github.com/arenaxr/arena-py/compare/v0.11.0...v0.11.1) (2024-09-23)


### Bug Fixes

* **auth:** fix failed auth when switching browser vs headless ([2d22acb](https://github.com/arenaxr/arena-py/commit/2d22acb06d70b619b37be72ee0c834ae4fe0df67))
* **docstring:** add falsy default values to docstring params ([9d831d8](https://github.com/arenaxr/arena-py/commit/9d831d8cc4f84056b6c37adfb630641a175a596f))

## [0.11.0](https://github.com/arenaxr/arena-py/compare/v0.10.3...v0.11.0) (2024-09-20)


### Features

* **auth:** add google limited input device auth flow ([#195](https://github.com/arenaxr/arena-py/issues/195)) ([7e2bfef](https://github.com/arenaxr/arena-py/commit/7e2bfef8e7bad45d0b9754d7998ab82235ca8860))


### Bug Fixes

* **auth:** fixed signout not removing gauth token ([7d15b3f](https://github.com/arenaxr/arena-py/commit/7d15b3f7e48e6e0538c2488941b984005d182d43))

## [0.10.3](https://github.com/arenaxr/arena-py/compare/v0.10.2...v0.10.3) (2024-09-03)


### Bug Fixes

* typo len check of rot input ([e0af8c5](https://github.com/arenaxr/arena-py/commit/e0af8c56ee0029aba865496ccc1eb24f8eb6d133))

## [0.10.2](https://github.com/arenaxr/arena-py/compare/v0.10.1...v0.10.2) (2024-08-13)


### Bug Fixes

* bump requests dependancy ([e3b8a04](https://github.com/arenaxr/arena-py/commit/e3b8a048356de5256d97e4427bac81c8aa386948))

## [0.10.1](https://github.com/arenaxr/arena-py/compare/v0.10.0...v0.10.1) (2024-08-09)


### Bug Fixes

* add exit() when disconnected ([28944e2](https://github.com/arenaxr/arena-py/commit/28944e28fce168860137e531221a214282fc8761))
* **auth:** log additional error messages during http errors ([bce90b7](https://github.com/arenaxr/arena-py/commit/bce90b7bce28d9694c55839620593b3fb07cdfa8))
* **auth:** remove automatic browser open for 4xx status ([937a867](https://github.com/arenaxr/arena-py/commit/937a867b95c5ac3544148d4728dbcee068ef905e))
* better error handling on malformed tokens ([0dd7a62](https://github.com/arenaxr/arena-py/commit/0dd7a620c93d4e677f9ddc379237df830762e75e))
* **obj-model:** sync with latest schema, add ObjModel ([646baea](https://github.com/arenaxr/arena-py/commit/646baeab5e0bfa89d7ac183e64cc977ef2918087))
* print error msgs on exit ([2200159](https://github.com/arenaxr/arena-py/commit/220015928c71e1172e0b3022f385844bc3188537))
* replace program object from persist ([ca9b71a](https://github.com/arenaxr/arena-py/commit/ca9b71ac7623d537ff8d7d1f4836896fffe04ed5))

## [0.10.0](https://github.com/arenaxr/arena-py/compare/v0.9.6...v0.10.0) (2024-05-06)


### Features

* **urdf:** add urdf model support ([04ebf90](https://github.com/arenaxr/arena-py/commit/04ebf904171399bc2ea638d5058f2015fb6545e0))


### Documentation

* update schema docstrings to latest version ([b792bf2](https://github.com/arenaxr/arena-py/commit/b792bf20c0d0b69178a1d458da817681015ea899))

## [0.9.6](https://github.com/arenaxr/arena-py/compare/v0.9.5...v0.9.6) (2024-04-08)


### Bug Fixes

* bump version from removing pypi tests ([1aa1c88](https://github.com/arenaxr/arena-py/commit/1aa1c8874025769067bdc672268acc9f532c7070))

## [0.9.5](https://github.com/arenaxr/arena-py/compare/v0.9.4...v0.9.5) (2024-04-08)


### Bug Fixes

* bump version ([54f8aaf](https://github.com/arenaxr/arena-py/commit/54f8aafbdb061e95d97efac1b3b0d9266aef8dfa))

## [0.9.4](https://github.com/arenaxr/arena-py/compare/v0.9.3...v0.9.4) (2024-04-03)


### Bug Fixes

* allow arbirary args for Scene(cli_args=) ([ecd2fdd](https://github.com/arenaxr/arena-py/commit/ecd2fddb7bd8ccb4aa2e8c6464ba68f67ef0b996))
* **auth:** display entire json in arena-py-permissions ([65b534a](https://github.com/arenaxr/arena-py/commit/65b534a915974e8b8b3230d44e30fddf9a81d49a))
* property accesses ([75b3fc6](https://github.com/arenaxr/arena-py/commit/75b3fc6e0985d918b080d303ec2e6f6fea6d7497))


### Documentation

* update objects/attributes to latest schema ([325bc49](https://github.com/arenaxr/arena-py/commit/325bc49a1b58dcf631b2e46ae1686ea3cd8defae))

## [0.9.3](https://github.com/arenaxr/arena-py/compare/v0.9.2...v0.9.3) (2024-02-23)


### Bug Fixes

* bug with obj nonetype detected ([#178](https://github.com/arenaxr/arena-py/issues/178)) ([5343baf](https://github.com/arenaxr/arena-py/commit/5343baf57a04796804ce72fd8ef1de13be5a5bbe))

## [0.9.2](https://github.com/arenaxr/arena-py/compare/v0.9.1...v0.9.2) (2024-02-21)


### Bug Fixes

* **program:** prevent crash during telemetry ([ea53f19](https://github.com/arenaxr/arena-py/commit/ea53f1945676eb89ba9730c21ae9d37e142df47a))

## [0.9.1](https://github.com/arenaxr/arena-py/compare/v0.9.0...v0.9.1) (2024-02-21)


### Bug Fixes

* failed animation object access as obj/dict ([1c78cd1](https://github.com/arenaxr/arena-py/commit/1c78cd1c3166047bd37585fa5767d076921caea9))
* telemetry check for type failing in delete ([31916f3](https://github.com/arenaxr/arena-py/commit/31916f3015c28477701d5f8a4f8e17a6601215df))

## [0.9.0](https://github.com/arenaxr/arena-py/compare/v0.8.0...v0.9.0) (2024-02-12)


### Features

* add basic telemetry to scene ([5702fd0](https://github.com/arenaxr/arena-py/commit/5702fd03e7eddeef825b0914a48d6b846873807b))
* add basic telemetry to scene ([f50a399](https://github.com/arenaxr/arena-py/commit/f50a399e6a6e9818d6750f3e6eaa72d680c9b386))
* Add program object and publish program stats ([212383a](https://github.com/arenaxr/arena-py/commit/212383abda45af4bef77333fee9c6245255f67ff))
* central environment vars file and documentation ([7c95f47](https://github.com/arenaxr/arena-py/commit/7c95f479159b2073ac97514f99e5baf24b5d91c1))
* central environment vars file and documentation ([abc1ab7](https://github.com/arenaxr/arena-py/commit/abc1ab776f4695cd6ed89a2bacf918e012ffad50))
* **objects, attributes:** added automated support for full schema with docstrings ([#171](https://github.com/arenaxr/arena-py/issues/171)) ([359181f](https://github.com/arenaxr/arena-py/commit/359181f293fe14ec1536be81ee8d4d2a39b39c3b))
* **objects:** adding examples for new schema objects ([e2081b3](https://github.com/arenaxr/arena-py/commit/e2081b3febca8425718a37c99879a338ccdd37d0))
* send queue length; minor fixes ([186a7e8](https://github.com/arenaxr/arena-py/commit/186a7e89a33d7937b47864c29a0f594b5be178d3))


### Bug Fixes

* better/more tracing and exit handling for telemetry ([07c8e2b](https://github.com/arenaxr/arena-py/commit/07c8e2ba9897fde3e0d23638e08d533c8cf8456f))
* better/more tracing and exit handling for telemetry ([c4eba98](https://github.com/arenaxr/arena-py/commit/c4eba982c8d6dbfad12984b111ed71841e5b704f))
* bump test ([4e27806](https://github.com/arenaxr/arena-py/commit/4e2780615bf875eb2fcda65c13a59d4bb9f18a35))
* merging with current head ([f044a15](https://github.com/arenaxr/arena-py/commit/f044a1581ef1d383fcf2be92fd9297735dd3801f))
* merging with current head (2) ([4fa95b5](https://github.com/arenaxr/arena-py/commit/4fa95b58ee13d646d9a3a0cb46ca77a7f72e7193))
* minor fixes; add documentation ([3d4146c](https://github.com/arenaxr/arena-py/commit/3d4146c8e54d8c031e0052efb087556a5e62097d))
* minor fixes; add documentation ([4e208ac](https://github.com/arenaxr/arena-py/commit/4e208ac016c76a5820f375181ae2b97073fd3db1))
* missing files for small refactor: env_vars to env ([4cf9f7e](https://github.com/arenaxr/arena-py/commit/4cf9f7e8816bfd51e041aefeb637498e4eab7e8b))
* missing files for small refactor: env_vars to env ([aa891ad](https://github.com/arenaxr/arena-py/commit/aa891ada1d7c7b3ca0590ab5fbe95971994a7241))
* move command interpreter setup to scene ([9b285d1](https://github.com/arenaxr/arena-py/commit/9b285d1a2b7b524cd26f69924cc3f223048fd916))
* move command interpreter setup to scene ([9bc081d](https://github.com/arenaxr/arena-py/commit/9bc081dad2e1c30e90ee5f81e77091defa1724ad))
* pin opentelemetry version ([48d1f00](https://github.com/arenaxr/arena-py/commit/48d1f00f0584d253671523c85cb1a3be6e5df6ba))
* program object id ([145d55c](https://github.com/arenaxr/arena-py/commit/145d55cdf3dad4afaff419deef7cbb187bcf887f))
* remove exit hooks ([b8d118b](https://github.com/arenaxr/arena-py/commit/b8d118bb000cb8fb2d466c2b69cd4ffe19d0859e))
* remove exit hooks ([9ba28f5](https://github.com/arenaxr/arena-py/commit/9ba28f5faed6163057d30702eaca1ce409da0d21))
* show public attributes only ([056ff57](https://github.com/arenaxr/arena-py/commit/056ff57672d2a0aef0076b8a533e1f32f57e3ed7))
* show public attributes only ([b162145](https://github.com/arenaxr/arena-py/commit/b1621451c9f239e655eafe12d2727ef9e4c2fdb4))
* small refactor: env_vars to env and ProgramStats to ProgramRunInfo ([f52c157](https://github.com/arenaxr/arena-py/commit/f52c157c4d869326459cc6b52f08ff172efeaf0e))
* small refactor: env_vars to env and ProgramStats to ProgramRunInfo ([47a98a9](https://github.com/arenaxr/arena-py/commit/47a98a91b8c14ca6e2b5a25832599d9b168d1a6e))
* some docs and scene check ([1a12c51](https://github.com/arenaxr/arena-py/commit/1a12c51478ab56ae734e85f152d6712afe6bc383))
* some docs and scene check ([a5ebe5d](https://github.com/arenaxr/arena-py/commit/a5ebe5d753c4efd17b9d2a1269816eca336a222f))
* **text:** don't pre-populate 'text', users may use correct 'value' ([323d2c8](https://github.com/arenaxr/arena-py/commit/323d2c880d9c918270242aec80d7b071c22ad07d))
* use env vars from constants throughout ([01e5404](https://github.com/arenaxr/arena-py/commit/01e5404e573f6d1ff677a073a7afe8ae110e50e7))
* use env vars from constants throughout ([adadfd1](https://github.com/arenaxr/arena-py/commit/adadfd1da45eb5070c8105246150e9f0f8a326e5))
* when no tracing is defined ([52abf13](https://github.com/arenaxr/arena-py/commit/52abf13292248a3777a9aab06319568e46db701e))


### Documentation

* minor fix ([40875da](https://github.com/arenaxr/arena-py/commit/40875da27072ed5aea58be691b9a4c8442a4da40))
* restore py usage notes ([0106936](https://github.com/arenaxr/arena-py/commit/0106936e40e35f863893c56d6ef26e481fe00c4c))

## [0.8.0](https://github.com/arenaxr/arena-py/compare/v0.7.0...v0.8.0) (2023-11-01)

* **BREAKING CHANGE**: All `arena-user` attributes (descriptors of users in the scene) now are published under the
                       `arena-user` key within the `data` block, rather than the top-level or directly under `data`
                       of the of the MQTT message.

### Features

* add grabbing example ([6f3a04a](https://github.com/arenaxr/arena-py/commit/6f3a04ab5f5397e6984b7679c33b99dc9b901ade))
* add grabbing example ([ce9d236](https://github.com/arenaxr/arena-py/commit/ce9d236e0235cc9443aa11da98ac458ec7384bac))


### Bug Fixes

* add dur for anims for delayed_prop task ([fdd09f1](https://github.com/arenaxr/arena-py/commit/fdd09f1ab9bb5953985a9e79818f400fab6a1df8))
* **camera:** publish/read all camera data in data block ([04efd0d](https://github.com/arenaxr/arena-py/commit/04efd0da84df4d820297a91df3a4ffeb06a10620))
* check user in rigs dict before delete ([ea57f0f](https://github.com/arenaxr/arena-py/commit/ea57f0f9d91f873dbd931351790b8956a37d2775))
* **particles:** add support for spe-particles componenet ([005a19b](https://github.com/arenaxr/arena-py/commit/005a19b36c513100f959d47f55e937cb6cc42fb8))
* publish reset rig for new users ([24f1696](https://github.com/arenaxr/arena-py/commit/24f1696810da03f45fd7ffa26fa16dfc08718db1))

## [0.7.0](https://github.com/arenaxr/arena-py/compare/v0.6.0...v0.7.0) (2023-09-05)


### Features

* add support for controllers ([3ee739c](https://github.com/arenaxr/arena-py/commit/3ee739c21fc8123ddb3bed695279d20f27845e19))


### Bug Fixes

* **auth:** add CLI warning for publishing without permmission. Closes [#160](https://github.com/arenaxr/arena-py/issues/160). ([d639609](https://github.com/arenaxr/arena-py/commit/d639609543dd41af373aa9872b5a92716d7892fc))
* **auth:** add test hints for missing browsers ([7187cca](https://github.com/arenaxr/arena-py/commit/7187cca7044d8b22b8309f4496367ba339a4416a))
* **auth:** allow auth flow to print url regardless ([a28d38e](https://github.com/arenaxr/arena-py/commit/a28d38e3059289aa0c8cc76fd405fb53d88ca89c))
* **auth:** improved error messaging when browser undetected ([0f7a4dc](https://github.com/arenaxr/arena-py/commit/0f7a4dc15e4613a46ea5bbbcf115e26002056b6f))
* **auth:** remove deprecated console-only auth flow ([1f4d88f](https://github.com/arenaxr/arena-py/commit/1f4d88f73bbaf88df3bf07185df72952f7ba5569))
* **auth:** resolve errors when saved mqtt token is empty ([d38587f](https://github.com/arenaxr/arena-py/commit/d38587f70a666231d37fdcf474441a981d80a2ee))

## [0.6.0](https://github.com/arenaxr/arena-py/compare/v0.5.7...v0.6.0) (2023-08-31)


### Features

* add initial UI elements ([547fe8d](https://github.com/arenaxr/arena-py/commit/547fe8d84fbfe4c09f4e5b6dd76c90b68afb480b))


### Bug Fixes

* better handle skipped keys in json preprocs ([886e20c](https://github.com/arenaxr/arena-py/commit/886e20cfbca525157b78b1a319d4b26ee2273259))
* calibrator x-axis arrow rotation ([902a64d](https://github.com/arenaxr/arena-py/commit/902a64d5853f0e143ec7ca530db006cb35a92f7e))
* Followup Animations with end state update ([8009a6d](https://github.com/arenaxr/arena-py/commit/8009a6d3077a694bd0d6bf2ede53fb0b16e01077))
* pop delayed_prop_tasks before json_encode ([a4eedcb](https://github.com/arenaxr/arena-py/commit/a4eedcbb0f4a971efc8f92550ccfbcd288bf3896))

## [0.5.7](https://github.com/arenaxr/arena-py/compare/v0.5.6...v0.5.7) (2023-08-03)


### Bug Fixes

* put back default start and end in Line ([5b24a40](https://github.com/arenaxr/arena-py/commit/5b24a40a8342b110421998781caa975b0c983c7e))

## [0.5.6](https://github.com/arenaxr/arena-py/compare/v0.5.5...v0.5.6) (2023-08-03)


### Bug Fixes

* [#142](https://github.com/arenaxr/arena-py/issues/142) ([53d0688](https://github.com/arenaxr/arena-py/commit/53d06887476acb7087f1397055d8b1cd314cbd56))

## [0.5.5](https://github.com/arenaxr/arena-py/compare/v0.5.4...v0.5.5) (2023-08-03)


### Bug Fixes

* color accepts floats, but casts to int; Line start and end implicitly converts to Position ([3684684](https://github.com/arenaxr/arena-py/commit/36846840b5dcc58acb354b57bd94576e37a33393))

## [0.5.4](https://github.com/arenaxr/arena-py/compare/v0.5.3...v0.5.4) (2023-08-01)


### Bug Fixes

* fix github publish action ([74d43ad](https://github.com/arenaxr/arena-py/commit/74d43ad5a5ecfd9db4c8e4236915a8b94122721e))

## [0.5.3](https://github.com/arenaxr/arena-py/compare/v0.5.2...v0.5.3) (2023-08-01)


### Bug Fixes

* fix github publish action ([3927c99](https://github.com/arenaxr/arena-py/commit/3927c9976fb6f82dbd772f6f5090d3d7e9316dc9))

## [0.5.2](https://github.com/arenaxr/arena-py/compare/v0.5.1...v0.5.2) (2023-08-01)


### Bug Fixes

* fix github publish action ([a8b894a](https://github.com/arenaxr/arena-py/commit/a8b894a6b92b1182d6ba5f7feadf764f0fd73e4f))

## [0.5.1](https://github.com/arenaxr/arena-py/compare/v0.5.0...v0.5.1) (2023-08-01)


### Bug Fixes

* add default web_host = arenaxr.org ([aa7ab26](https://github.com/arenaxr/arena-py/commit/aa7ab2619b0a59f4c0a6542ba83a00637d321b15))
* stop pushing to test.pypi.org ([670c33b](https://github.com/arenaxr/arena-py/commit/670c33b65904bc83feed933dac2c02002634656d))
* updated to avoid pypi filename collisions ([bb05487](https://github.com/arenaxr/arena-py/commit/bb0548768c72bc6bce8f3778231e59cb9867b9b9))

## [0.5.0](https://github.com/arenaxr/arena-py/compare/v0.4.5...v0.5.0) (2023-08-01)


### Features

* add interpreter ([237b3ac](https://github.com/arenaxr/arena-py/commit/237b3ac21c85224c95f9d8fcd5fa362f530d5456))
* add interpreter to event loop; improve exit ([f1812f0](https://github.com/arenaxr/arena-py/commit/f1812f05ddc1073a7fb257ddd2ef1f3755a0cf5e))


### Bug Fixes

* datetime serialization ([30d0f45](https://github.com/arenaxr/arena-py/commit/30d0f458e253832e8ddd8da533cb66b9e3f05472))
* get calls; add msg rates ([e592a62](https://github.com/arenaxr/arena-py/commit/e592a6259417c9313931be17af035e3013bb2dc8))
* move interpreter to a thread ([1066565](https://github.com/arenaxr/arena-py/commit/10665656a8efd046ba8fb01c6c8ae6b21f46fca3))
* paho-mqtt update to 1.5.1 still works end_callback ([ff4ec5e](https://github.com/arenaxr/arena-py/commit/ff4ec5e5bae49147d2d1d0b573778c591939ce4d))
* restore end_callback mqtt with paho 1.5.0 ([a32c086](https://github.com/arenaxr/arena-py/commit/a32c0862e58ff6becce3a01f4b849dcbf99ef92f))

## [0.4.5](https://github.com/arenaxr/arena-py/compare/v0.4.2...v0.4.5) (2023-07-05)


### Features

* Reconnect MQTT client after disconnect ([7e2069a](https://github.com/arenaxr/arena-py/commit/7e2069a3513542f86f686390fe1454429d4db342))


### Bug Fixes

* mutable default arg for thickline ([68c5db2](https://github.com/arenaxr/arena-py/commit/68c5db23a5ddd30e47489fd6071de189f1573a15))
* variable typo 'quaternion' ([db8fff8](https://github.com/arenaxr/arena-py/commit/db8fff863985bc229aa82fedc20ff79a620e407f))


### Miscellaneous Chores

* release 0.4.5 ([99b86d7](https://github.com/arenaxr/arena-py/commit/99b86d7619309320fabb452bb5d372241d82971c))

## [0.4.2](https://github.com/arenaxr/arena-py/compare/v0.4.1...v0.4.2) (2023-06-06)

### Bug Fixes

* **calibrate:** merge in user database branch ([#139](https://github.com/arenaxr/arena-py/issues/139)) ([b2d3210](https://github.com/arenaxr/arena-py/commit/b2d3210ecc0836e9a9f211b893ed14a4c519e8af))

* **rotation:** stopped using scipy for euler<->quaternion conversions

## [0.4.1](https://github.com/arenaxr/arena-py/compare/v0.4.0...v0.4.1) (2023-05-26)


### Bug Fixes

* **mqtt:** Users should only define main WEB host, our backend supplies MQTT host ([#137](https://github.com/arenaxr/arena-py/issues/137)) ([4376842](https://github.com/arenaxr/arena-py/commit/43768424c4b48953166967594faee4e747eaff72))

## [0.4.0](https://github.com/arenaxr/arena-py/compare/v0.3.0...v0.4.0) (2023-05-25)


### Features

* add calibrate vr helmet tool ([#133](https://github.com/arenaxr/arena-py/issues/133)) ([0bd1359](https://github.com/arenaxr/arena-py/commit/0bd135904574bb26425a253ed4e67a7c92fa2697))


### Bug Fixes

* add entity primitive ([9531be8](https://github.com/arenaxr/arena-py/commit/9531be849b32938ea694bafe9e8727e5da3268f0))
* **cli:** add debug cmd to cli args ([0206452](https://github.com/arenaxr/arena-py/commit/0206452ba50f8bfcd7b5bf2d0806e89c8d34163a))
* remove all rewriting of hostname ([eabb32d](https://github.com/arenaxr/arena-py/commit/eabb32d237749048294735b36128ebaad510b726))

## [0.3.0](https://github.com/arenaxr/arena-py/compare/v0.2.1...v0.3.0) (2023-04-12)


### Features

* added scene.delete_attributes() to null attribute(s) ([50f8ae6](https://github.com/arenaxr/arena-py/commit/50f8ae6bd2f18556714f95a5bdc924b3ade570a4))
* added VideoControl attribute binding ([9f3bb2b](https://github.com/arenaxr/arena-py/commit/9f3bb2befc771ab9edf092714be1093fd36c9728))


### Bug Fixes

* future-proof more attributes, allowing arbitrary parameters ([c61e551](https://github.com/arenaxr/arena-py/commit/c61e551e7b9700556639fc42d538e4df3db14e8d))

## [0.2.1](https://github.com/arenaxr/arena-py/compare/v0.2.0...v0.2.1) (2023-03-15)


### Bug Fixes

* **mqtt:** use proper UTC timestamp for Zulu ([057e535](https://github.com/arenaxr/arena-py/commit/057e5358e9b11441851b108b4fa7566efa681789))
* remove deleted users from scene.users dict ([d962acd](https://github.com/arenaxr/arena-py/commit/d962acd15a46e13df6b48eb92f6d348c2224ac31))
* **rotation:** fixed euler 2 quat conversion ([41cdc50](https://github.com/arenaxr/arena-py/commit/41cdc5020d2e3dfd27c6935333898d111249222d))


### Documentation

* update a-frame links to 1.4.0 docs ([b3ee05e](https://github.com/arenaxr/arena-py/commit/b3ee05e5a503e0d275937d18a582850c71b80fa6))

## [0.2.0](https://github.com/arenaxr/arena-py/compare/v0.1.46...v0.2.0) (2023-02-02)


### Features

* **mqtt:** always publish quaternions on wire format to avoid persist euler-&gt;quat merges ([4a582d4](https://github.com/arenaxr/arena-py/commit/4a582d4ff8286c91b43594bb1eac24f850e18c00))

## [0.1.46] - 2022-13-20
### Changed
- Fixed some small bugs.

## [0.1.45] - 2022-12-20
### Changed
- Account for `arenaxr.org` as hostname for legacy applications.
- Fixed some small bugs.

## [0.1.44] - 2022-06-06
### Added
- Scale param to `cli_args`.
- Support for `Device` and `Scene` in the same script.
### Changed
- Refactored auth with data encapsulation.
- Fixed several small bugs.

## [0.1.43] - 2021-11-17
### Added
- Device sensor connections: `device=Device(host="arena.org", device="robot1")`.
- More error handling for network configuration issues.

## [0.1.42] - 2021-10-04
### Changed
- Improved auth flow when CWD is Home.
- Check for expired local MQTT token.

### Added
- CLI option for all apps: `Scene(cli-args=True)`.

## [0.1.41] - 2021-09-08
### Changed
- Revert using orjson library.

## [0.1.40] - 2021-08-20
### Changed
- Use orjson library for faster JSON parsing.

## [0.1.39] - 2021-07-28
### Added
- Attribute `jitsi-video`.
- MQTT CLI pub/sub scripts: `arena-py-pub` and `arena-py-sub`.

### Changed
- Remove local objects when receiving `delete` message.
- MQTT CLI auto-generates topic from `object_id` when undefined.

## [0.1.38] - 2021-07-06
### Added
- Auth scripts: `arena-py-signout` and `arena-py-permissions`.
- Ability to request video token.

### Changed
- Improved auto-detect signout when server changes.

## [0.1.37] - 2021-06-23
### Changed
- Google OAuth localhost flow restored.

## [0.1.36] - 2021-06-14
### Changed
- Google OAuth localhost flow removed, replaced with console flow.

## [0.1.35] - 2021-06-08
### Changed
- MQTT broker connection uses encrypted TLS.

## [0.1.34] - 2021-05-18
### Changed
- Remove default color from `Object`s.

## [0.1.33] - 2021-05-18
### Added
- `Object`s start with a default color of `(128,128,128)`.
- Add first draft of arena-py CLI (similar to mosquitto_pub/sub)!
Usage: `python3 -m arena -s <scene> -a <pub/sub> ...`
Type `python3 -m arena -h` for options.

### Changed
- Do not accept None for host, realm, scene in `Scene` constructor.

## [0.1.32] - 2021-05-16
### Added
- Programs will now disconnect and exit on an exception.
- Added try except block on message parsing.
- `WindowsSelectorEventLoopPolicy` added for Windows Python >=3.8

## [0.1.31] - 2021-05-10
### Changed
- `add_msg_callback` auto subscribes to topic.
- Possibly fix `Color` bug with invalid colors.

## [0.1.30] - 2021-04-29
### Changed
- Remove top-level landmark type.

### Added
- Replace with new landmark attribute.

## [0.1.29] - 2021-04-29
### Changed
- Auto-detect headless auth from SSH terminal.
- Remove localhost tests from debug flag.
- Color bug fix (blue and green were flipped).

## [0.1.28] - 2021-04-16
### Changed
- Reworked env/local token storage.

## [0.1.27] - 2021-04-15
### Changed
- Better timing on `scene.run_forever`.
- Move MQTT token check to work better on ARTS.

## [0.1.26] - 2021-04-07
### Changed
- Fix additional numpy and scipy version issues.

## [0.1.25] - 2021-04-03
### Changed
- Downgrade numpy and scipy versions.

## [0.1.24] - 2021-03-31
### Changed
- Bug fix with `ThickLine`.

### Added
- Add various example programs for every attribute and object.
- Add `TextInput` attribute and example.

## [0.1.23] - 2021-03-21
### Changed
- Queue all incoming MQTT messages for processing and remove `network_loop_interval`.

### Added
- Add `end_program_callback`, which is called whenever client disconnects.

## [0.1.22] - 2021-03-13
### Changed
- Remove `Color` in `Material` deprecation.
- Fix undeclared variable `password` bug.

## [0.1.21] - 2021-03-07
### Changed
- Async MQTT loop cancellation bug fixes.

## [0.1.20] - 2021-03-07
### Changed
- Event loop bug fixes.

## [0.1.19] - 2021-03-02
### Added
- `on_msg_callback` receives __all__ messages, including duplicates from other callbacks.
- Object children now have the class variable `object_type` which is the name of the object_type for the class.

### Changed
- Library calls `get_persisted_objs` on connect to cache persisted objects.
- Object instances now all have `clickable` property which checks if the Object is clickable.
- Improved event loop using more advanced asyncio for MQTT client loop and message processing.

## [0.1.18] - 2021-03-02
### Added
- Use `scene.get_persisted_objs()` to get all persisted objects in a scene.

### Changed
- Improved message parsing and Object creation whenever a message arrives.
- Callbacks and event handlers now take __three__ arguments (`scene`, `obj`/`evt`, `msg`). `scene` is a reference to the scene.
`obj`/`evt` is an `Object` or `Event` (depending on the callback/handler). `msg` is the raw JSON message if needed by user.

## [0.1.17] - 2021-03-02
### Changed
- Event handler bug fix.

## [0.1.16] - 2021-03-01
### Changed
- Bug fix with turning dictionaries into Material as.

## [0.1.15] - 2021-02-27
### Changed
- Bug fix with get_persisted_obj. Ensures that `persist` is True.

## [0.1.14] - 2021-02-24
### Added
- Allow user defined username and passwords with env vars `ARENA_USERNAME`, `ARENA_PASSWORD`. Need to
specify both to bypass auth.

### Changed
- scene callbacks (`on_msg`, `new_obj`, `delete_obj`, etc.) have an `Object` instance as an argument rather than dict.
- `get_persisted_obj` returns an `Object`.

## [0.1.13] - 2021-02-19
### Added
- Support for scene landmarks with the `scene.add_landmark` method.

### Changed
- Bug fix with `scene.new_obj_callback` which didn't work well with code that updated `scene.users`.

## [0.1.12] - 2021-02-19
### Added
- Support for user callbacks (`user_join_callback`, `user_left_callback`).
- Use these callbacks to handle when a user joins and leaves, respectively.
- `scene.users` will give now you a dictionary of users, mapping `object_id`'s to `Camera` objects.
- Add Changelog.md to keep track of changes.

### Changed
- `Arena` class renamed to `Scene`, but using `Arena` is still allowed. Updated examples to reflect this.
- Tiny bug fix with `update_objects`.
