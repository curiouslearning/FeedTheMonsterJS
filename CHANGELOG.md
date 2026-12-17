

## [1.9.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.8.0...1.9.0) (2026-12-17)


### Features

* Updated Assessment Embedded package with Pashto Assessment ([f4dd80f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f4dd80fcf224b96b0309b48c0942b479c51b2757))


### Bug Fixes

* Added handling for mini-game pause handling (FM-1016) ([53ec95b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/53ec95b126b61fc37e872a0170f3e3a62ba43abd))
* Handle the timing of mini game event and rive monster animation (FM-1012). ([c560ab0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c560ab0465f8aa8a8fdda53b87ddab886d451c04))
* revert appVersion camelcase to snakecase and bumped the core version ([559ba5e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/559ba5e7d63cd9a20710760661a4130877c5bd9c))
* sync package-lock.json with package.json ([c5ddcdf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c5ddcdf0dc993bd2c7b36852d35c889cc6163742))
* Testcase fixed with camelCase appVersion ([82405c1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/82405c1a2d5c94d995198a3779e18f7e49baf35b))

## [1.8.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.6.4...1.8.0) (2026-08-19)


### Features

* Added playwright and config for e2e testing, converted testcase to scripts and dry running scripts generated with claude code ([#1989](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1989)) ([2e7116d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2e7116dbfff3dec916935f51a64492fb0bc2f195))
* FM-909 QA automation for FTM to Assessment survey ([#1985](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1985)) ([143b536](https://github.com/curiouslearning/FeedTheMonsterJS/commit/143b536b38126fc1bfcb83cdd4157e1fc4e37412))
* FM-945 Refine Gameplay E2E Automation to Support Dynamic Assessment Trigger and Complete Level Progression ([#1988](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1988)) ([1ec7b9a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1ec7b9a2ad3e5be42068765e635eb31a7d77c200))
* FM-949 Added e2e playwright automation to circle ci/cd pipeline ([#1992](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1992)) ([a5a859a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a5a859aaec0bb85dc2629db0c9599de32d755f5d))
* FM-966 QA Automation coverage for failed level flow. (Playwrigh… ([#2002](https://github.com/curiouslearning/FeedTheMonsterJS/issues/2002)) ([96eedd9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/96eedd909e6764f53c4e6103e962775242f8af3f))
* FM-967 QA Automation coverage for Replay level flow. (Playwright+Claude) ([#2001](https://github.com/curiouslearning/FeedTheMonsterJS/issues/2001)) ([0f9a7bd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0f9a7bd159ffe5b22c15da713285c717ee60d71c))


### Bug Fixes

* [MR-177] Added logInitialSummaryData and schema of summary data ([bbde04e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/bbde04e07515e74ae491b4043b42a4203f4505d7))
* E2E test fails in CI/CD pipeline after deployment ([c8ed76e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c8ed76e959b3adce2257752ed72800e9186536a6))
* E2E test fails in CI/CD pipeline after deployment ([42352e0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/42352e04809f9a9d2202888fa1381adff31b1749))
* Fix: Added a fix to a bug that  causes the game to get stuck before mini-game shows up (FM-973) ([54567e6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/54567e67f80e145bfbd692174d0b810df41037f5))
* Fixed the failed jest test cases due to bundle issue ([ed40cc8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ed40cc868656d4d2d8825628d25f1398e613be9c))
* npm issue fixed ([016f873](https://github.com/curiouslearning/FeedTheMonsterJS/commit/016f873e8a12f656ee0d7e7f8f975fe8bc2018ff))
* Updated spec file by adding jira ticket details (FM-973) ([973c4aa](https://github.com/curiouslearning/FeedTheMonsterJS/commit/973c4aa3307f856a32bcd66bad247d48c07ea96c))
* waitforStonesreday method added before drag and drop ([00e13f3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/00e13f3b67efc585a795c0f9b5a79d01e05fd9ba))

## [1.6.4](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.6.3...1.6.4) (2026-08-17)


### Bug Fixes

* [MR-177] Added logInitialSummaryData and schema of summary data ([7c86d29](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7c86d291d786cc7e9fdcf0bb85a71dee0bf16e15))

## [1.6.3](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.6.2...1.6.3) (2026-08-13)

## [1.6.2](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.6.1...1.6.2) (2026-08-12)


### Bug Fixes

* Fixed the failing npm dependency issues ([ee61ea6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ee61ea6dd7cf1dab7f3b0d550bac3bad8ee1002f))
* Fixed the failing npm dependency issues using nvm ([8b5db28](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8b5db2860117c3125ab33279996f60184cae15ac))
* Nvm issue fixed ([a2facf4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a2facf469a88a66078faeedac3b26205cb0d95db))
* Package lock regenerated ([7bfced7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7bfced7102adc0607674a9bce254eaa7b34e4f31))
* removed nvm import ([abe9d66](https://github.com/curiouslearning/FeedTheMonsterJS/commit/abe9d663194d1fa188312f28b121fe0b6a40aa35))
* removed the npm run installation and rely on bundled cimg/python-node ([be27120](https://github.com/curiouslearning/FeedTheMonsterJS/commit/be27120b5553206c30b10345d7ebcafbfd430487))

## [1.6.1](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.6.0...1.6.1) (2026-07-08)


### Bug Fixes

* updated assessment-survey package to 1.2.0 to include english assessment ([be61438](https://github.com/curiouslearning/FeedTheMonsterJS/commit/be61438313b283016b028ffbcace1d5a587472cd))

## [1.6.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.5.1...1.6.0) (2026-07-02)


### Features

* [MR-83] register container_app_version as a Firebase user property ([3d28bcc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3d28bcc5ac76561a1edce698ae98e6beb0d9fd55))
* [MR-97] send sub-app appVersion to container as payload metadata ([e27dffd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e27dffd9fce11a069e74bc2bd6eb7734f3477176))
* add android interface level complete event bubbling (MR-61) ([#1950](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1950)) ([642cab9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/642cab9e1f883bf3ea0dd52092a043a8ed7f6cdb))
* added highest level reached in event bubble handling (MR-60) ([#1957](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1957)) ([2fb9be6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2fb9be6a6a3dca11154d9fd3cf29fd0faf16b3de))
* added level completed handler for anroid analytics strategy ([#1956](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1956)) ([bb70275](https://github.com/curiouslearning/FeedTheMonsterJS/commit/bb7027517a577dc81e5d37fcd0e4dc0317f9a271))
* tembarsa language + node-based wav to mp3 converter script ([#1986](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1986)) ([0bfb8a9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0bfb8a9bd80829c849520680eaa958be686b1d67))
* wrap event bubbling in feature check (MR-91) ([#1960](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1960)) ([0f88940](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0f88940d4f80408e237866a406aed10cd603b644))


### Bug Fixes

* [MR-50] add Kembata language content ([fbac14a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fbac14a046cdbe44bb8cd718b22a3c0f2baec8d3))
* [MR-77] added "puzzle_completed" event to Firestore ([226fa95](https://github.com/curiouslearning/FeedTheMonsterJS/commit/226fa95f4cfdc9dffba42fa729a0b686020d4413))
* added guard for calling updateHighestLevelReached for replaying a level ([2f1d204](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2f1d204d6ca04ce139869ae5bff572377f121779))
* added require unit testing deploying epic branch ([4cd2c3c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4cd2c3c506d549de7969d68c0b3434e63d1e9e64))
* highest_level_completed is now 1-based indexing ([#1959](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1959)) ([92728e1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/92728e1f34985386d466786c4fa43c71fa016f3e))
* switch to snake case for app_version ([bd7a678](https://github.com/curiouslearning/FeedTheMonsterJS/commit/bd7a6780641c1c28be70d52038df4c0586690046))

## [1.5.1](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.5.0...1.5.1) (2026-06-04)


### Bug Fixes

* [FM-919] forward pseudoId to embedded assessment as user-id ([#1969](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1969)) ([31f0023](https://github.com/curiouslearning/FeedTheMonsterJS/commit/31f0023ba3c90451d0975a020fbc32bc42d45980))
* added fade in fade out animation on Assessment Overlay ([39fd9cd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/39fd9cd28cc4ec2928b27846d8debc9ac42a2de6))
* Added layout alignment of assessment treasure chest to canvas minigame treasure chest (FM-914). ([01dcc7f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/01dcc7fe525950df87c4ab6273fc8bb8c68cd842))
* Added subscription clean up and updated test case (FM-914) ([fa4795b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fa4795bb3cd1c0845a2a9c672a1bb453a760a0fd))
* added transition on the from assessment to minigame ([d14c1c8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d14c1c857080fa501580c196ac7eee40554d4bb3))
* Clean up implementation for handling the alignment of treasure chests (FM-914) ([ab5790f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ab5790f2c26392c4046b4d60eda99539e9ed264c))
* fix for the update prompt to only appear after the update has been completed in the background ([9e1493d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9e1493daf31b47370e642488d23f958ecdbc69fa))
* FM-901 Option click sfx does not play in offline mode in Assessment embedded mode. ([74cc1df](https://github.com/curiouslearning/FeedTheMonsterJS/commit/74cc1df98519054e7f422f942506eb63f1a89650))
* FM-901 Option click sfx does not play in offline mode in Assessment embedded mode. ([#1962](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1962)) ([fac3b09](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fac3b09a9069e3dbdc8911f878ecc79e4e94b207))
* FM-910 chest  images replaced ([#1967](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1967)) ([086286c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/086286c50c8f70448cb8e9ef1ca507aa3b59be61))
* using dev tarball package for the assessment temporarily ([eb0f0d3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eb0f0d34c032bef0c15325ae47acfb56da047773))

## [1.5.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.4.0...1.5.0) (2026-05-04)


### Features

* [FM-833] Implementation of dynamic configuration for assessment integration ([#1915](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1915)) ([cef2bd6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cef2bd6f1fd760a7ce7b612387e39cfaf8fe560a))
* FM-840 Retrigger for the assessment survey ([c0ff0e0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c0ff0e08dbd1e53475d74c2baffa1f989d6f1a6a))
* implemented a timeout-registry for the scheduler handling of the timers disposal ([#1908](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1908)) ([ab144c1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ab144c13a73e180ad8669f714f9e17b344d63437))
* initial draft for assessment integration using an NPM Package ([1e9ea77](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1e9ea7773be129e7054d9a849f294c6913855317))
* updated feature flag package to 1.3.1 ([3c986ba](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3c986ba99daae2f74ef2ac38bfa002c5a1c3e190))
* used embed-mode attribute for easier opt in ([b604cc3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b604cc3ae12416f1c36c06b472f4e393033a1653))


### Bug Fixes

* [FM-821] trimmed audio for spanish language ([#1912](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1912)) ([b397a33](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b397a33a5b4ce843ec5f012e1db1108006553c22))
* [FM-821] trimmed spanish audios ([#1909](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1909)) ([b0521c6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b0521c6aadea27759d03225f9205d7f33f1e26d7))
* [FM-857] integrated new callback to be used via setHostIntegrationCallbacks from the assessment ([2b8ae36](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2b8ae363844715ae7df0d18c6542e4d3d870bf0a))
* [FM-875] resolve assessment asset paths for FTM subpath deployments ([f526e09](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f526e09f504f9d6363039cf04ce0e046f7b1ff02))
* [FM-882] hidden the assessment element while it is still loading ([6340728](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6340728d4d66abb5a4808fc5260cd99668b5ad36))
* [FM-890] support explicit assessment data keys for FTM assessments ([b641621](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b641621a74cb67bc57d67f4c157ecde50d471891))
* [FM-895] fix for race condition on the update prompt not appearing when there is an update ([605831b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/605831bf1cfdaa9c4a43d0ef4e6a9aa9f1b06a9e))
* added dispose for feedback text ([#1906](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1906)) ([ad2dd03](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ad2dd03ae9209f68de42135ce28d020a60b5d191))
* catch fix for foldering structure ([9068ae2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9068ae2b7ccaa1600a3a1f6d85058128b4b29484))
* catch fix for foldering structure ([bec559b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/bec559b8119d7741682c9d6932343ed97b9e272b))
* disposed minigame when disposing gameplay ([79b840f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/79b840f472bda4395c8b34e3db851d3a03e28749))
* fixed npm run dev to always compile the build folder when ran ([3df3063](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3df3063f2e520b807579b60d125d1015500aa4ad))
* Fixed the assessment load issue on minigame level and puzzle 1 and 5 ([eb99e16](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eb99e16bb1de9b3f5b5cf9e530949f94346ba9d0))
* FM-880 Assessment Triggering Outside Allowed Puzzles (After Puzzle 5) ([0b2ddf2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0b2ddf230b0dcde667cbe33295c50fe544e98435))
* hide dev buttons including assessment button when going out from start scene ([d1526e5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d1526e5419ac412f74b7f6b99904c00c3ff92cea))
* normalized the filename of the audio assets from assessment to always be lowercase the same with how assessment handle the filenames there ([e2063fd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e2063fd9c2da921bae7002839ae4ebd9fbb72cb1))
* removed duplicated firebase name ([2385d26](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2385d262e297d6fa886d516f0e2ebf9a404e4fdc))
* removed extra package ([2782288](https://github.com/curiouslearning/FeedTheMonsterJS/commit/27822882dec78b33f58152dd19aa995057da0fbf))
* removed inline css for assessment dev button ([7b00629](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7b00629b437ebf5aefa992579ea9229a2e49665d))
* temporarily added tarball of assessment package in FTM so that the project can be used ([37d3948](https://github.com/curiouslearning/FeedTheMonsterJS/commit/37d3948ef756ddad7843d710e31bfbc346b2579d))
* unit testing for dev button ([56b40b2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/56b40b29bad78b20d359dd0597dfb45e2714ed14))
* unit testing missing mock ([7381fd5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7381fd5d36d7926668bbef6d539ddc53cbb604d7))
* updated analytics package to 1.3.1 ([257471f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/257471f2a67249baa9b427c6322b4130387558c6))
* updated assessment package to 1.0.0-rc.1 ([4ca4d0d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4ca4d0d8745b928ab6fd2db5aa23429532713034))
* updated curiouslearning/assessment-survey from 1.0.0-rc.3 to 1.0.0-rc.4 ([a2366da](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a2366daa36c3ade211537ed9b6b0b8d9f4a1ac3e))
* use trimming and 'english' fallback for lang in AssessmentLevelState constructor ([83a3d77](https://github.com/curiouslearning/FeedTheMonsterJS/commit/83a3d77836657b828972015ea76faf881af8c450))
* used pubsub instead of passing the callback as options ([5f9953a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5f9953a8e5d8d3e92766fcf1b796a4f8b960e49b))

## [1.4.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.3.1...1.4.0) (2026-02-02)


### Features

* resetting back to idle after playing a puzzle ([#1890](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1890)) ([8c16d55](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8c16d557d0f8cb66bf0d65f768e2bfc1fdffc6bc))


### Bug Fixes

* fix for pressing the prompt when the tutorial has been finished from that level (FM-826) ([572ccf3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/572ccf3a3cfaeb8a85745bdb22eb71c3bc14b367))
* fix for resetting the time on non tutorial levels ([b579e27](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b579e278330a2f27387e2f206ba3c517386a297b))
* Fixed FM-816 Stones Become Non-Interactive After Dropping/ hovering When Timer Expires. ([#1893](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1893)) ([e83a3aa](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e83a3aa370d8626167b1ec0b0c6a2acdaae2c868))
* Fixed Unintended Unpause When Selecting Retry or Level Selection (FM-812). ([#1895](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1895)) ([a404d6d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a404d6d0d058edd0e5a6a3bcab79786b2ac3f363))
* FM-818 Stones From Previous Puzzle Remain Interactive After Mini-Game Trigger on Timer End. ([#1896](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1896)) ([5c1a97f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5c1a97f6bfb1c449f3df8c11d76ef3ac400f325e))
* Setting up monster evolution api! ([#1889](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1889)) ([df90f9e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/df90f9ef646e95be0a5f8ad91ea9b66c89be5ea8))
* show bonus star only if the normal stars are same or lower ([23fd74a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/23fd74a4e86d908b5665a6440b5b2a979488f65b))

## [1.3.1](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.3.0...1.3.1) (2025-12-30)


### Bug Fixes

*  FM-798 Intro audio cut off after navigating from level-end to level selection screen. ([#1881](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1881)) ([0fe5cd3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0fe5cd3f2359d6a8f7bedfc5dbee87acdaef3e38))
* added success level check on stars to collect from previous level ([#1869](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1869)) ([ee8d930](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ee8d9305b057608aeedf6096e543f9210ce6eea9))
* always download the latest sw.js [FM-749] ([#1870](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1870)) ([0d178ac](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0d178ace14c10c2c19cde5d7c1ea7cbc9f4eed88))
* Delay before progress jar ([21870b8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/21870b8d0b44cfa6754e6cc35080980cd41447d8))
* Feedback resolved for FM-760 and fixes to level selection getting stuck issue ([#1863](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1863)) ([544d692](https://github.com/curiouslearning/FeedTheMonsterJS/commit/544d6920b5152f9dc6e9359406423d418512cb67))
* Fixed buttons and levels proceeding when previous level is failed, and used png asset instead of svg for treasure chest (FM-788 & FM-787). ([#1871](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1871)) ([7655895](https://github.com/curiouslearning/FeedTheMonsterJS/commit/765589541796ad2716b5b0e8eac2015cc1b84455))
* FM-760 Fixed the issue due to delay animation was not completely visible ([d7c3cdf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d7c3cdf7f6e28346b6209795dafe96dd4eac0a2c))
* FM-760 SFX Delay issues fixed ([#1862](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1862)) ([87fbb77](https://github.com/curiouslearning/FeedTheMonsterJS/commit/87fbb775206181e0b5783de1017c60a384e64d9e))
* FM-786 Fixed Responsiveness issue in the Level icon icons and star scores in Level selection screen. ([#1872](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1872)) ([17070a9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/17070a967fecbbac58a306cfaf2536d02736ca97))
* FM-797 Fixed Unlocked Levels Not Clickable Until Level 1 Is Reopened After completing 10 level ([#1879](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1879)) ([451c604](https://github.com/curiouslearning/FeedTheMonsterJS/commit/451c6042637922dd2115bcbdb03384f9297a8b20))

## [1.3.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.2.0...1.3.0) (2025-11-20)


### Features

* FM-621 SFX for bonus star ([#1856](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1856)) ([e248af0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e248af02c40ec8e330c7eb1ef7210b56712e922f))


### Bug Fixes

* FM-621 Animation playing twice fixed ([4fa78fc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4fa78fccd4bb4b4c3a48bc1533dab0c314c9009d))
* FM-621 Animation playing twice fixed ([#1859](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1859)) ([53f1c5b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/53f1c5bbd55a8a1be04e1cd808224bd02ce81448))
* FM-621 bug fixes ([149191f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/149191fef6147f1bc6a4ab80d573e325ecea009b))
* Updated logs, variable naming and how asset is loaded (FM-748 and FM-749) ([#1855](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1855)) ([1e65bb4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1e65bb4df0a602d4def076c5bff13a352273163b))

## [1.2.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.1.0...1.2.0) (2025-11-10)


### Features

* FM-615 UI update: Level selection star collection from 3 -> 5 ([#1826](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1826)) ([7b02294](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7b0229464df177dba5177f027b6a7153267e88d2))
* FM-622 UI update: Level end star collection  3 -> 5 ([#1832](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1832)) ([50bd1ff](https://github.com/curiouslearning/FeedTheMonsterJS/commit/50bd1ff2c293b081a2c31124a8feed1f09b14f16))
* Implement Rive-based Progress Jar Animation for Monster Progression (FM-688) ([#1831](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1831)) ([6a4877c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6a4877cb6c55cef10c12aae2ea09f104d3a941ac))
* Revise puzzle progression into 5 star progression (FM-620) ([#1834](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1834)) ([9171a76](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9171a7616216bce3228877e12b40eee836f623d5))
* Updated assets by replacing special egg with treasure chest (FM-682). ([#1838](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1838)) ([c65d457](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c65d45709e709f04d8b427fe9ec0b31fb6be3826))
* Updated FM-736 logic  from 60% stone spawning to 60% game completion and 90% cuttoff for bonus star. ([#1842](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1842)) ([5d9423f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5d9423f9819e36995451f11a4e0f735fe8165caa))
* Updated logic for validating if progress jar should appear (FM-688) ([#1833](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1833)) ([f645b8c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f645b8cb91b035e5b17664f2561ba87533638c9f))


### Bug Fixes

* deployment issue package update ([afed25c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/afed25c3544b5762e038cfa1fa8b086f55d5fbc6))
* Fixed stars always showing regardless of score count (FM-744) ([#1840](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1840)) ([6115eaf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6115eaf1df8298d982b31bcc8865832982711b01))
* FM-745 UI issues related to 5 star score in different screens ([#1843](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1843)) ([d4b0da6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d4b0da6b3c2e2c79207a8ea98b50ac9660e47c11))
* sync package-lock.json with package.json ([fd9f111](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fd9f11132159eba35563c03a8cc35d6d336a9136))

## [1.1.0](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.44...1.1.0) (2025-10-10)


### Features

* [Gameplay] Pulsating effect of the first letter of the word (Fm-509) ([#1687](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1687)) ([81f3086](https://github.com/curiouslearning/FeedTheMonsterJS/commit/81f30864ffc04521bad7909a5e239fc5d07481bc))
* Add @cl/analytics from npm ([43b066a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/43b066ad2d92a7c4764fd33fa05d9774cbdaebbc))
* add additional css rule for tablet ipad (FM-484) ([#1721](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1721)) ([5774952](https://github.com/curiouslearning/FeedTheMonsterJS/commit/57749528cb6e17d10e2a3e2084c1c610f839d5e5))
* add statsig config similar to firebase config ([cef76a1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cef76a1c03ba2c985da8e5ea2d8586f1bf27ecbe))
* Added cache invalidation job in s3-delpoy-workflow (EN-64) ([#1757](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1757)) ([47854d1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/47854d108b7be85b22570246f1a5bc2fa9967809))
* Added Cursor Component and TrailEffectHandler (FM-470). ([#1653](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1653)) ([a02f11e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a02f11ecddfe71864beb8047154c4c15819731e6))
* Added Letter Puzzle Tutorial (FM-482) ([#1648](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1648)) ([9070b16](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9070b1623143e7b676e22ed276ef66c6b9d5feed))
* Added RuntimeLoader to use Rive WASM in cached (FM-503) ([#1663](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1663)) ([f744fa4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f744fa42a50cb27b550b8792dc1c9565dda00849))
* Added RuntimeLoader to use Rive WASM in cached (FM-503) ([#1664](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1664)) ([8815aa9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8815aa9956e2f2649e1a76d1df3a146c7827b2c0))
* Added slots and text reveal for audio spelling game (FM-516) ([#1769](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1769)) ([716ddfb](https://github.com/curiouslearning/FeedTheMonsterJS/commit/716ddfbc6541663bdc8e37766967b049424c6b8f))
* added temp callback to proceed with the game segment (FM-593-patch) ([#1797](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1797)) ([79975bc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/79975bc48403d9b9824ae29c96962ed7670f7bb8))
* adjust pulse speed (FM-509) ([#1712](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1712)) ([7f12ac5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7f12ac5379eecd3d53d94536f1dd786f3f00b5c6))
* Analytics event object factory/tracking DRY approach ([60e9c7d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/60e9c7d7ee08a5401e4272afc413685f45eefdb0))
* Changed the logic of slots to show in all spell sound puzzle not just in tutorial (FM-516) ([#1770](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1770)) ([ac64b49](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ac64b49328e4ec2ac490830949554946bd5111f6))
* Code clean up and updated conditions on rendering tutorial and trail effects (FM-482 and FM-470). ([#1674](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1674)) ([cfe4a75](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cfe4a753ddb8beb56514f31fc020197580288acd))
* config additions ([3a4b983](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3a4b9835ce902581d53b01a84aafa280056d3301))
* CR-213 Dari language build ([#1799](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1799)) ([9384be0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9384be07442d0655f77682021f812ca0c244dc57))
* Create .coderabbit.yaml for auto reviews ([d7282c9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d7282c90e599b9d2ef83410d1a93b4cf76ad9d97))
* create letter puzzle class and puzzle handler (FM-466, FM-486) ([#1652](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1652)) ([ca594a4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ca594a48df0870ba23f183772848b986522f62c8))
* Created Mini Game Service and Mini Game Structure for FTM (FM-609) ([#1792](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1792)) ([4101bb2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4101bb2c60e9f6dede45aa2c8ed5225f3cda4502))
* Created Tutorial Handler for handling Tutorials (FM-542) ([#1686](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1686)) ([ffb0b2b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ffb0b2bf56bb5daf0f21d9518d692b8b92f4366f))
* Evolution animation implementation from phase 2 to 3 and phase 3 to 4 , FM-498 FM-499 FM-500 & FM-501 ([#1727](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1727)) ([6e32565](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6e32565c2be8b375a2bf83ca8360bbe6077d17d8))
* Fixed every loop breaking too early (FM-557). ([#1716](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1716)) ([d2317b0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d2317b0cb92459a3381ab232c0367b3d7fa9ac71))
* FM-544 Start the timer only after the tutorial interaction or after duration. ([#1713](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1713)) ([fe69d6d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fe69d6d41278c906396271289fd974f29822e3b5))
* FM-545 Adding the tree log to the rive file for fixing alignment issues. & FM-487 updated with hitbox logic to place new rive animation ([#1697](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1697)) ([8fa0a6c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8fa0a6c9f3485f92c107b067c282239848afe04f))
* FM-593 & FM-600 Treasure chest animation with closed and open treasure chest and properly animating in between game play with overlay and spawning stones after treasure chest opens ([#1795](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1795)) ([53552b0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/53552b0746c232cc3aa7dc5fcee2b9f9054cc1da))
* FM-598 Treasure chest mini game: Stone click animation ([#1803](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1803)) ([cb4c3e8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cb4c3e85343c6ba4eb6b83472648dc6632003350))
* FM-599 Treasure chest mini game: SFX ([#1813](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1813)) ([ce03183](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ce03183e625156c3402fb86de3f1e85293e4d5ec))
* FM-656 Mini Game animation transition and optimization of minigame initialization logic ([#1808](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1808)) ([2603488](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2603488c7d8b77c2020c0e8e6b40957233da16b1))
* FM-684 Syncing test and develop branch also bumping up version with v1.0.47 ([#1811](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1811)) ([686d561](https://github.com/curiouslearning/FeedTheMonsterJS/commit/686d56141d42e5de504599d97704011a47711bd5)), closes [#1790](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1790) [#1769](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1769) [#1770](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1770) [#1773](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1773)
* hand pointer adjustment stable adjustment in css (FM-484) ([#1724](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1724)) ([215470a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/215470a3496078ca0d88694a337d403d8fdb9e10))
* Implement a sound effect when timer has already started for all the gametypes (FM-560) ([#1730](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1730)) ([20fa100](https://github.com/curiouslearning/FeedTheMonsterJS/commit/20fa100b42c3ecb2f57a36c995962f7c4ad8bb2f))
* Implement Word Puzzle Tutorial Using Reusable Component (fm-483) ([#1709](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1709)) ([6ed2722](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6ed27228548754828141a64bc1634c3b70ac688a))
* Improved prompt audio play when clicked  (FM-555). ([#1729](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1729)) ([e84c17d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e84c17d72a7555f85be4d641806b2cee2dacbe22))
* Letter pulsation in word in Spell (FM-513) ([#1750](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1750)) ([2b47410](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2b474105d58f382681f3441b4ecc72ad737e07af))
* Match sound tutorial (FM-484, FM-549, FM-417, FM-418) ([#1717](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1717)) ([91519a9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/91519a9165b9b1cf2346754b5f4be4bde30bdb9a))
* Merge analytics configs ([284b904](https://github.com/curiouslearning/FeedTheMonsterJS/commit/284b904bbcbe2fdecbd3fbf6541a413497b9351f))
* patch fix issues raised during testing (FM-577) ([#1756](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1756)) ([953962e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/953962e95a992f45d0d812eb11c7fab0498e7cdb))
* Patch fix logic for cleaning tutorials specifically for word puzzle tutorial (FM-511). ([#1755](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1755)) ([4f5af2e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4f5af2e5166fbb38728556dce1540f1cf3be628c))
* Prepared the logic for stone-to-star conversion logic (FM-627) ([#1794](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1794)) ([12f3d99](https://github.com/curiouslearning/FeedTheMonsterJS/commit/12f3d99314352f277203946efb151514b8eab1e7))
* re-add missing logic due to merged conflict (FM-484) ([#1715](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1715)) ([b30d724](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b30d7240cb5e12b973283279b1b0250004a0727a))
* Re-apply FM-577 missing code. ([#1767](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1767)) ([09f1b75](https://github.com/curiouslearning/FeedTheMonsterJS/commit/09f1b75c6a1cf519c8a68455377b07aea2bb9796))
* remove hand pointer icon when on click (FM-518) ([#1725](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1725)) ([f44bb6b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f44bb6b8f17e3bf02076c12735cfd57aecce9f10))
* Spell sound tutorial - Updated audio logic for Auto replay (FM-577) ([#1751](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1751)) ([30597f7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/30597f7f12556943daec1c8f3e2fc57ddd3c2d8b))
* Support treasure chest in between gameplay (FM-603) ([#1787](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1787)) ([c4b91bd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c4b91bd4b299b6cfa8e2f53fa0052bc9db253e2c))
* Trigger treasure chest mini game mechanics implementation (FM-594) ([#1807](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1807)) ([88f2907](https://github.com/curiouslearning/FeedTheMonsterJS/commit/88f2907ce7e01a058ea3e1ca0721f2b099b6da8a))
* Update base firebase integration, to use the new analytics package ([7c157ae](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7c157aebb40385f9cfdb8038b32ef6a9f0f8f692))
* Update firebase integration spec with proper mocks ([3a14409](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3a144099da4d66f73623f87fcbd5b483b66f8346))
* Update logic to add and remove Next and Replay button on level 1 and other levels also check last level doesn't have next button. ([#1780](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1780)) ([7ffd3c5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7ffd3c5edc3ea77a386554af301463dc7b8ed6ff))
* Update the firebase integration singleton, with async init and normal getInstance ([c608eeb](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c608eeb1275790e7ad825f08116c473e454e4cd1))
* Updated logic to stone draws on word puzzles (FM-557). ([#1710](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1710)) ([a987830](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a9878300fead1d48b6c2f8bb72e9b6f37f1bfc8c))
* Updated logic values on drawing stone drag on tutorial (FM-510) ([#1698](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1698)) ([7088c80](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7088c80a9e237e992946dce717cd73e5cf48de56))
* Updated Play Audio Button Asset for Audio Puzzle ([#1711](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1711)) ([44b4960](https://github.com/curiouslearning/FeedTheMonsterJS/commit/44b49609bff909ed97ddf7996a8295816c3e53d0))
* Updated spell word audio logic and added patch fix to tutorial error undefined (FM-516). ([#1774](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1774)) ([a209ad6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a209ad6646efc9b4426470b902df7b5720b63f06))
* Updated Tutorial Drag Drop Point and Added Clear Tutorial Feature (FM-510 & FM-542). ([#1694](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1694)) ([fe3443e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fe3443eda6bd66a6568c97b3569414b55e7a362d))
* Updated Tutorial gameplay for Spell (FM-511). ([#1748](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1748)) ([480d47e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/480d47e82c6d639f380d91a7ec2e443425510eef))
* Upgrade the analytics version to 1.3.0 ([ebe96d7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ebe96d7e0c97e131fd42600c82b4afe0436f492e))
* Urdu language build ([4a8e60a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4a8e60a373c92957aaf9255668a10ac68f26eea0))
* Urdu language build ([fb15720](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fb1572022135a7e47ec6f1b0407a40563980497e))
* Use Firebase getInstance and initialize it in FTM.ts ([9403acb](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9403acbd24e637e57905d09126cffb7fe7539b4c))


### Bug Fixes

* [FTM-689] Added DeltaTime for Treasure Stones Animation. This fi… ([#1818](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1818)) ([3e57183](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3e5718384fe809d0678af9849b839fbefcb4fa57))
* [FTM-689] Added DeltaTime for Treasure Stones Animation. This fix is needed since different device has different refresh rate. ([1315da8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1315da8556a1114212c8c760c7a3526170b3f01a))
* Allowed retry scene name to be re-instance (FM-554). ([#1700](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1700)) ([1bbdcf4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1bbdcf48b1382309802ca102b96cca050d897c4f))
* attempt to fix the start scene spec track method error in circle CI ([e7c0bc1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e7c0bc176c5db24e3cc3c9b9cc3c4658f79a7f61))
* change Number to number types ([e77476d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e77476d49a361af0b9a2fd97d8618b66c1c9638d))
* Directory name updates ([04a8789](https://github.com/curiouslearning/FeedTheMonsterJS/commit/04a87899349db84b5af734c88feede9c0c3d6a34))
* double Letter word highlighted text (FM-530) ([#1678](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1678)) ([6806eda](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6806edab765d35d384113286d8155fec44211e50))
* farsi json ([fb235bd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fb235bd2f3cb0e1a833767eaf139d2fbeb082e58))
* farsitest & arabictest hotfix ([de26a0a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/de26a0a282b75c6a42c85374d81421cf8065a43b))
* Feedback text displays in the level-selection screen when we quickly change the screen. (FM-587) ([#1759](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1759)) ([9afe837](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9afe8377f654cf8a862b2c86a32dae6db09dec3a))
* Fix for FTM stress reloading (FM-532) ([#1680](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1680)) ([b00eb54](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b00eb54ddb6831c9516e1d6b4f6165fff2838c9e))
* Fixed word tutorial showing way too fast before the stones are in position and fix for click pointer in audio (FM-606). ([#1784](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1784)) ([b24bd02](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b24bd02ae56f34b022dc4eec4526b4c334a1f3be))
* Fm 492  Config changes in webpack config file ([#1660](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1660)) ([95a0bc0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/95a0bc0040a0bc20b7344ae94e13b8764ef64eba))
* FM-437 responsive issue on short devices ([#1676](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1676)) ([aa0b7f0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/aa0b7f026809ac4c420669fb016182bd5a990dce))
* FM-465 Stone pixelation issue fixed ([#1646](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1646)) ([d3f6783](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d3f678383777f7463c620e29734bebea0ef5c1ac))
* FM-487 Responsive issue fixed on web version ([#1661](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1661)) ([e021496](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e021496f60465156a2d44a2f8a7db8c15692394e))
* FM-491 The screen and the canvas is getting zoomed in FTM app. ([#1651](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1651)) ([aca0ad8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/aca0ad8422258351d3d13099fcd08ab215d8d0fa))
* FM-541 & FM-487 Hitbox issues on some devices and alignment of monsters using aspect ratio logic ([#1691](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1691)) ([045a5d2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/045a5d27863588e6513b29620b565b63f4cf0337))
* FM-553 Wooden log with the rive animation will appear above the blue background in the level-end screen. ([#1706](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1706)) ([f813580](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f81358023f1c7c1d61f554c7162bd1e0b37216f5)), closes [#1413](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1413)
* FM-568 The drag tutorial gets interrupted when device screen goes to sleep while the tutorial is playing.  ([#1773](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1773)) ([964b84e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/964b84e54f7fb203e8b1452ccd847e276ed847b2))
* FM-584 Stone lag issue on gameplay while playing 5th & 6th level ([#1754](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1754)) ([6002aa4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6002aa4237e6e55d170f8bb53ec2599bcb1af91d))
* FM-589 Kannada language: stone to letter fit ([#1758](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1758)) ([542d841](https://github.com/curiouslearning/FeedTheMonsterJS/commit/542d841f3d25f6d686bddd55a1eea3afe27ee251))
* FM-596 Highlighting of the letter in Match First level type fixed for Arabic farsi and other RTL Languages. ([#1776](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1776)) ([7d7bafd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7d7bafd4808c6fd66a2c755013e515983f40dd7f))
* FM-599 Fixed audio length from 0:12 to 0:24 with fadein and fadeout ([4427015](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4427015b46b691fe912e9687e02a0d868af01ab9))
* FM-690 Fixed Level Replay Issues: Premature Level-End Screen and Gameplay Not Paused During Mini-Game ([78119e3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/78119e3e08a1623cd06bc80562544f3d47bf1119))
* FM-692 Tap Interaction Not Registering for Top Stone When Multiple Stones Overlap & position issue in Web version. ([87a9106](https://github.com/curiouslearning/FeedTheMonsterJS/commit/87a91067bb644cb80a76e4d59366cd4571ab5d62))
* FM-692 Tap Interaction Not Registering for Top Stone When Multiple Stones Overlap & position issue in Web version. ([#1819](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1819)) ([378b5a0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/378b5a0c9444d730b21bb020899375e104247b4d))
* FTM Analytics: Updating Firebase class and Variable names along with test cases as well! ([78684ff](https://github.com/curiouslearning/FeedTheMonsterJS/commit/78684ff7a3812012ecebad90848c3ed06e21d58a))
* minor error line removal in level selection screen ts ([410c5f5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/410c5f51a8ba0ea4a735fbc0e23f85b6a9447031))
* minor track issues for CI builds ([addfee2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/addfee20202e0fc99067b77ef69b104b923c79f8))
* move the timerStartSFXPlayed flag from loadpuzzle to initnewpuzzle to make sure when initializing new puzzle, timer start sfx will set to false. ([#1742](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1742)) ([df00ee5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/df00ee57889c560f53d877bd5f1c64f7b78d9411))
* package version updated ([9cb1c76](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9cb1c7620864ba7dd38e462931d2b9f6d3c6d339))
* parsing error in .coderabbit.yaml ([7c7a3c7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7c7a3c7ea101c61b37c94cca721d6d0d970a2c7e))
* Patch fix for redirect on gameplay (FM-532) ([#1684](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1684)) ([7d47f79](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7d47f792a7d337628a914d555a2811c9d3ff04b9))
* re-added package lock.json ([9f4f6f8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9f4f6f872e02cf95999ef6e4bc537458255dce22))
* Readded changes of recent FM-516 line of code. ([#1777](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1777)) ([63f7d4a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/63f7d4a9f1cdc2efba26efc3ae98ffce234e89b4))
* relase note manual update ([e9633a0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e9633a02403f7e71c23fa4e6590fc2ac5874af67))
* Removed a tutorial hide logic which was hiding the tutorial in word puzzle after one letter tutorial ([#1772](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1772)) ([9820663](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9820663a8ad1589e1aa26db9d98cace9fc93a810))
* Renamed playFeedbackAudios to playAudioQueue (FM-469). ([#1649](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1649)) ([efaa517](https://github.com/curiouslearning/FeedTheMonsterJS/commit/efaa51762e4c5f455049f3d0dfd0c42535458dbf))
* RTL prompt issue ([5a4daec](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5a4daecfbad4150c55e1e786efc010674ef5ca0a))
* Standardize foil string to a,c,t for Firebase & Statsig ([5d22e5a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5d22e5a32fa0f15eed0753b95f4b3c7dba23d603))
* Star Count Increases on Level Failures, skipping Monster Evolution Animation (FM-580) ([#1745](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1745)) ([a187eef](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a187eefdba127d078bc57f5303c8d7cf9913e541))
* Stones Not Auto-Appearing in Next Puzzle After Timer Expiry Without Interaction (FM-572) ([#1723](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1723)) ([08a3b93](https://github.com/curiouslearning/FeedTheMonsterJS/commit/08a3b93eca7c5fa1223fa99dc2810944c898536c))
* tamil build ([9d0473c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9d0473ce7951a118f22d92114693f53fcc766760))
* the CI error and comment out USER_CLICKED event just in case ([92c95af](https://github.com/curiouslearning/FeedTheMonsterJS/commit/92c95af4d6f89cb7115765528c4c35a9ea7fc6f3))
* the dev button in prod env (FM-531) ([#1683](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1683)) ([4e1d4c8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4e1d4c80c395c5accf402e3c8398d64bc72a99bb))
* The intro audio plays in the background in Gameplay screen and other screen. (FM-504) ([#1666](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1666)) ([b251614](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b251614759db1dda532cf35367d9e6928bb24875))
* the issue on sfx playing when tapping the monster and the delay start of the start timer sfx in low end devices (FM-650) ([#1737](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1737)) ([f8d04bc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f8d04bca116b1870a761106d3da09526306d35c0))
* The new analytics implementation mocking issues ([0cf1cca](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0cf1cca98bf94354923c9e8df4a03c81216ba71c))
* Updated caching of rive assets. ([#1656](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1656)) ([cf6f60e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cf6f60e2a977765e7885ae3b065f1b915ae4cb57))
* updated release notes for v1.0.46 ([5628854](https://github.com/curiouslearning/FeedTheMonsterJS/commit/56288540a23640d8e8c727b3ce5779e6a1414dc9))
* Updated SW file with latest rive file ([#1704](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1704)) ([c5ed9a2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c5ed9a251e0a1c7bf02cd5d31f2c599f0ef1138d))
* WIP fix for FTM stress reloading (FM-532). ([#1679](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1679)) ([7c39ba7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7c39ba7f21dcb9d8ed5057753acc26826205c27c))

## [1.0.46](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.45...1.0.46) (2025-08-25)

### Features and Bug Fixes
* feat: Changed the logic of slots to show in all spell sound puzzle not just in tutorial (FM-516) #1770
* feat: Added slots and text reveal for audio spelling game (FM-516) #1769
* feat: Updated spell word audio logic and added patch fix to tutorial error undefined (FM-516). #1774
* fix: Re-apply line of code of FM-516 recent changes. #1777
* feat: User experience for redundant audio icon click (FM-555) #1729
* fix: FM-568 The drag tutorial gets interrupted when device screen goes to sleep while the tutorial is playing. #1773
* chore: FM-605 Develop to Test code merge #1775
* optimize: Refactor Prompt Text Class (FM-586) #1765
* optimize: Refactor Prompt Text Class (FM-586) #1762
* feat: Spell sound tutorial - Updated audio logic for Auto replay (FM-577) #1751
* feat: patch fix issues raised during testing (FM-577) #1756
* feat: Re-apply FM-577 missing code. #1767
* fix: FM-589 Kannada language: stone to letter fit #1758
* fix: Fixed word tutorial showing way too fast before the stones are in position and fix for click pointer in audio (FM-606). #1784
* enhancement: Updated prompt bubble rendering and its CSS styling (FM-597) #1781
* enhance: Updated css styling and adjusted how spell word audio puzzle is being handled with styling (FM-597) #1788
* enhance: Update css styling for prompt rending (FM-597) #1789
* fix: FTM Analytics: Updating Firebase class and Variable names along with test cases as well! #1779
* feat: Update logic to add and remove Next and Replay button on level 1 and other levels also check last level doesn't have next button. #1780
* fix: Pr for updating directory name to remove build errors! #1782
* chore: Test to production deployment v1.0.46 
by @ashwinnair-chimple in https://github.com/curiouslearning/FeedTheMonsterJS/pull/1791
 

## [1.0.45](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.43...1.0.45) (2025-07-14)

## [1.0.44](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.46...1.0.44) (2025-08-25)

## [1.0.43](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.42...1.0.43) (2025-06-10)

### Features

* feat: FM-545 Adding the tree log to the rive file for fixing alignment issues. & FM-487 updated with hitbox logic to place new rive animation #1697
* feat: Updated logic values on drawing stone drag on tutorial (FM-510) #1698 
* chore: QA unit test for FTM firebase custom event logging for Event Logs! #1699
* chore: Pre-test(develop) to test code merge with latest bug fixes and improvements from v1.0.41 #1702
* chore: Develop (Pre-test) to test environment #1707
* chore: (Test Env)Prod deploy to Production code merge #1714


### Bug Fixes
* fix: Allowed retry scene name to be re-instance (FM-554). #1700
* fix: Updated SW file with latest rive file #1704
* fix: updated sw file and code improvement #1705
* fix: FM-553 Wooden log with the rive animation will appear above the blue background in the level-end screen. #1706


## [1.0.42](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.41...1.0.42) (2025-05-31)


### Features

* add additional minor changes in button components (FM-296) ([9409b8a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9409b8a7de69ec309af9d216cf96f7aa3305f85b))
* add additional notes (FM-296) ([a81c326](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a81c32639580b66a39d92313b7b123ee801595d9))
* add comment to the function as well (FM-379) ([f696310](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f696310800f3436e31181c632adb249f0f57865c))
* Add screen transition (routing) analytics and event handling on the Start Scene (FM-291). ([#1460](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1460)) ([2f15ea5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2f15ea539ce493f1cd0a9a863d67281d12dca31c))
* Add SFX to evolution scene (FM-386) ([#1570](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1570)) ([d7d79b9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d7d79b90028787c414508d98a6abf10c79ac010c))
* add some notes to check after popup is implemented (FM-296) ([4cb651c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4cb651c7551a96923c3dd33490e955e6bd28e7e6))
* Added background evolution for different monster phases. ([c0b2119](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c0b2119e6fb1c1b9d2f62ddfe2d2f8c1b96fed2a))
* Added comments to explain the purpose of the method setRiveMinYAdjustment (fm-394). ([a9fb8a0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a9fb8a0e55f1d4b97f7cdc7c3f61b76890b224bc))
* Added evolution 2 in FTM (FM-399). ([#1577](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1577)) ([d909fab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d909fabc242f824c05de851c3882721680d425dd))
* Added new Phase 2 rive asset and removed the manual play of idle in gameplay-scene (fm-392). ([c2bfcde](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c2bfcdea07005ad68c9e594ac2cbef6245f294ae))
* Added new Phase 2 rive asset and removed the manual play of idle in gameplay-scene (fm-392). ([6a68629](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6a68629ef8a2bd450e2489ed0f5f4364fe4556eb))
* Added Rive Chew animation to Spit and Sad animation flow of Gameplay-scene (FM-432) ([#1589](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1589)) ([551e51d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/551e51d9b055f78cd885479059e8c7aca47a52e4))
* Added Rive Chew animation to Spit and Sad animation flow of Gameplay-scene (FM-432) UPDATED ([#1590](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1590)) ([800deaf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/800deaf4a5ae1b06bd1c742db5efb6d73afa37a8))
* added small jsdoc to moveCanvasUpOrDown functionality (FM-379) ([df2824d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/df2824d8410146faef3394a800d6105c6b9591b7))
* Added swoosh and poof sound effects during Rive evolution animation (FM-439 and FM-431). ([#1603](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1603)) ([ae6d0ab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ae6d0ab77a79ce224d1c7676f31b065aefd49fbc))
* adjust background elements and fix tab issues and updated the stone drop coordinates (FM-295) ([#1389](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1389)) ([2c7a141](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2c7a141eb44294cdf5ba6a890193c0671538787c))
* Adjust the position of the text-prompt in mid and small screen devices (fm-457) ([#1623](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1623)) ([120d882](https://github.com/curiouslearning/FeedTheMonsterJS/commit/120d88203786b9282d61de7fc85fc54303881f3c))
* Adjusted Stone Positions to avoid overlapping on Rive Monster ([#1399](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1399)) ([de8f62d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/de8f62dcdebc098e96ba085c83d10be0295af446))
* Adjusted the hitbox coordinates of where the stones should be dropped (FM-266). ([#1411](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1411)) ([db9e902](https://github.com/curiouslearning/FeedTheMonsterJS/commit/db9e9029581f5ff4c433f4f870f46a1a4590c246))
* animation draw simpler approach (FM-328) ([082f190](https://github.com/curiouslearning/FeedTheMonsterJS/commit/082f190b69ff02388dda1c4f609988ed8e1e0eab))
* applied additional changes from PR change request (FM-296) ([1401da7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1401da75acf9f3c70dc64d221c1424f8dcd917c8))
* apply additional changes (FM-328) ([216fcd6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/216fcd6a30bc9751ccec16aa08e90e2fc5170516))
* BasePopupComponent class implementation (FM-297) ([#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370)) ([e9671c3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e9671c3dd2f0499c515710bf19ab4424815570ad))
* Build folder update for FM-409 ([#1575](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1575)) ([928a60f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/928a60f9ad1f3026e6b9350431c96f516e9bcd2d))
* change placement of CTAs in levelend screen (FM-400) ([#1583](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1583)) ([7b1ca6a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7b1ca6ab2ac2989f4772d23cde3ffc5523c345bf))
* changing level buttons id name (FM-328) ([ff5c54c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ff5c54ca7761fd0a2677810be9918e9a62227a78))
* Code clean up and addressed review feedbacks (FM-375). ([d3923a4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d3923a4f953786cb011063f1556ac23dbb01e310))
* converting prompt text canvas to html (FM-463) ([#1634](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1634)) ([01e4d2c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/01e4d2c7ee875fb47ad2e20b4c8a37c06974f10a))
* Create a BaseButtonComponent to handle dynamic button UI and functionality (FM-289) ([#1395](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1395)) ([8554731](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8554731be11c99b02e31d58979dfe7d5dd51844a))
* Created a reusable component named BaseTutorialComponent (FM-481). ([#1642](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1642)) ([cb53154](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cb53154c01eecfbdb71e97f0f2762edfe0681a4f))
* fade in and out animation effect for the evolution animation (FM-385) ([41fdcda](https://github.com/curiouslearning/FeedTheMonsterJS/commit/41fdcdae985a4da719f2e11a8064e21bc1c7a64d))
* Fm 298 & FM 310 Refactor the Timer and  Clock Timer from Canvas to HTML  ([#1420](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1420)) ([d514234](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d514234a1ec078027b7ba7a7b5dfa57794a1e786)), closes [#1402](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1402) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-285 Game State Service Implementation ([#1382](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1382)) ([5cf24e8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5cf24e80a6e6a3fe14c873f30510f5eb56c6f987))
* FM-290 & FM-263 Added Common RiveMonsterComponent and Experimented Implementing Multiple canvases to check Rive Interactions. ([#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374)) ([ed163fc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ed163fc7cade6a08738672067e99243bfc0e6519)), closes [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-301 Refactor the End Scene UI from canvas to HTML, using background via BackgroundComponent & Rive Monster Component to load the Rive monster. ([#1394](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1394)) ([40c44e1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/40c44e1bf1722b388efcc490268a46a80507bfed))
* FM-302 Create the Level End Scene UI in HTML, supporting DOM ma… ([#1397](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1397)) ([76c9c03](https://github.com/curiouslearning/FeedTheMonsterJS/commit/76c9c035fb115b4b872708b6f19a0e9b6ad0bc3f))
* FM-389 Evolution animation and egg phase 1 monster aligned with proper layout implementation ([#1557](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1557)) ([ecc6ca3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ecc6ca39bc43cf56dd6a9882e7175d1eee0dfa4b))
* FM-411 FTM adult stage of magnet monster phase 4 implementation  ([#1596](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1596)) ([5a3653b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5a3653bcf8f4ad3263490d4bcda578ab4b1abf00))
* FM-417 New "clock" icon in gameplay screen ([#1582](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1582)) ([0b65e31](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0b65e31f9403f4eee0c86be8c7c2ac1c8f1cee1c))
* FM-427 Feedback font text outline changes to accommodate new backgrounds ([#1576](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1576)) ([6502543](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6502543c7e25fb7e2a88891446fb0e5b4aa6c3d0))
* FM-449 & FM-413 Manage all the assets format from .webp to svg & New text prompt icon in gameplay screen ([#1601](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1601)) ([f4ba2ca](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f4ba2cad544189d2b22eb0375837d84e151dd329))
* FM-453 Update asset for the previous/ back page button ([#1604](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1604)) ([6da1d95](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6da1d952a0b7530342966ab3fb490109fd9a21ec))
* FM-465 Fixing Pixelation Issues on Canvas (HTML) Using Device Pixel Ratio (DPR) ([#1638](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1638)) ([af7bf65](https://github.com/curiouslearning/FeedTheMonsterJS/commit/af7bf659a19aa76c77838d80cbcb7f0ee54f5421))
* Implemented Game-Settings and made adjustments to fully utilize Game-Settings and Game-State services (FM-390) ([#1550](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1550)) ([5d9e42b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5d9e42bdc784740058b78f0cb5a1f8754dc767f6))
* improve buttoncallbackfn (FM-328) ([3087c8e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3087c8eead19f863a767560ac61f908055607475))
* integrated feaeture flags ([dca3d89](https://github.com/curiouslearning/FeedTheMonsterJS/commit/dca3d899702d02d1683ee3c204e28e9731e55042))
* integrated google typescript style (FM-306) ([#1392](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1392)) ([ad987d5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ad987d5118b4e6aa8e18bf38635bf27d18d20bb9))
* Logic for showing evolution animation scene and updating evolution status in game settings (FM-380) ([#1554](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1554)) ([72169ff](https://github.com/curiouslearning/FeedTheMonsterJS/commit/72169ff6e6266f0aa69e7f5c4f39d9244a6c138e))
* making animation draw one liner approach (FM-328) ([e89ddf0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e89ddf07007f36ed24901c53a4251fa14ffcd943))
* monster evolution animation in level end scene (FM-379) ([#1547](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1547)) ([2607cc3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2607cc3b2e64337846370b48a01809f2a912c0cd))
* move click button animate in code ([00f5b94](https://github.com/curiouslearning/FeedTheMonsterJS/commit/00f5b943c9607e4d3222f78310afc419efd31dc9))
* pause the timer clock animation when the game is paused (Fm-448) ([#1614](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1614)) ([6241fda](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6241fdade3cf71aba90218cfea579ac5bf0af188))
* Reduced delay of reloading the puzzle and switching from gameplay to levelend (FM-434) ([#1592](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1592)) ([beec4cd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/beec4cd9e0ac3af349e1cc0618fc6cb7e2dd116d))
* Refactor all the buttons on Level End screen from canvas to HTML using the BaseButton Component and Game state Service (FM-328) ([8e51b72](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8e51b724c79a013db59c5f84dc5e06cd4a5d0a7d))
* Refactor ConfirmPopupComponent to use Html (FM-315) ([#1418](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1418)) ([edd744f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/edd744fed07c5019a6d1da9da16fdeb88c21b5bd))
* refactor pause popup component to use html (FM-314) ([#1412](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1412)) ([1f53241](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1f5324175e7feebab855f164db958deb8fadfff5))
* Refactor the Gameplay UI from canvas to HTML, using multiple/dynamic backgrounds via BackgroundComponent (FM-295) ([#1386](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1386)) ([e5e96cf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e5e96cfc8214b1d48bb40b3f6cbecd650486bb70))
* Refactor the Level Indicator from Canvas to HTML (FM-311) ([#1419](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1419)) ([597ec54](https://github.com/curiouslearning/FeedTheMonsterJS/commit/597ec54090a4088c205a3d4096f525af6eeeae99))
* Refactoring FTM gameplay from canvas to HTML ([#1402](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1402)) ([60812dc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/60812dc6370a91f936377a2bef0d351d3f4affbf)), closes [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* remove comment code (FM-379) ([b6c6306](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b6c63061376ce992b9d4bcf0b933e1a78371a13d))
* remove console log (FM-296) ([58b3a2d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/58b3a2d59855d8b7ee01720bcf8b26c010239148))
* remove consoles (FM-296) ([6600638](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6600638bf8765c1a284940030c2a4dfe8081d04c))
* remove unused code (FM-296) ([b83a0a0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b83a0a0f27a037ab11fd29c0930a27ca29dd8498))
* remove unused file (Fm-460) ([#1636](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1636)) ([abd89dd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/abd89dd28464725a7e792aa01b055606380105aa))
* remove unused imports (FM-328) ([402fb53](https://github.com/curiouslearning/FeedTheMonsterJS/commit/402fb536cefd400d008128e3e0ced289fc1b738e))
* removed console log. ([3effc9f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3effc9ff6cdc53bc80a1a10e1eb63ebe1670afde))
* Renamed methods in phases-background.ts ([859818e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/859818ed0ad6cb83d8c5a0e51415675c68f18635))
* revert file (FM-328) ([e264bd3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e264bd389e754765aea95f2d4fbd0aa12369881f))
* revert some code (FM-296) ([911b867](https://github.com/curiouslearning/FeedTheMonsterJS/commit/911b86708ec0aebffcad52bf4bdd37561d52192e))
* scale adjustments when click (FM-296) ([5b1ae33](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5b1ae3397f150fe014c4e6b65550081832b3a9b2))
* Scene-Handler Refactor (FM-300) ([#1393](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1393)) ([97f9ae7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/97f9ae7be491a7b73d1e2283987492c1f02c01b0))
* Separate Feedback Audio Logic from stone-handler (FM-485) ([#1644](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1644)) ([a179178](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a1791785a8b71c2c176bd491a4cdba6ee9b73528))
* Standardize local dev env (FM-305) ([#1388](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1388)) ([df0e52c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/df0e52c5b8b18438cdcb8959676516d6731429b4))
* unit test integration with config and initial spec file ([#1398](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1398)) ([1dc38a8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1dc38a8d6b84df53aa2a416051ed4c5f7539088a))
* update button icons in the levelend screen (Fm-413) ([#1595](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1595)) ([0d50765](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0d507651713d8517c08f911a67883eca47688afa))
* update canvas position to CANVAS_Z_INDEX_MAP (MF-385) ([595d6cc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/595d6cc46deb58f8b3f76312d0ea64b01b51f53d))
* update evolution rive file (FM-379) ([d045d5f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d045d5f1f0267186f4f792da515d973a093eeb85))
* update pause button in gameplay screen (FM-419) ([#1587](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1587)) ([102e3d4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/102e3d4b3c2abcc2dd891a2260cbdef2b4fbb2bf))
* update pause-button component (FM-296) ([5ed5601](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5ed5601157d4be000528758aa7705390205c86ea))
* Update Phase 1 magnet monster Rive file to fit new standard (fm-394). ([6930106](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6930106f6611b61d08de2474f862cbae0439533d))
* Update Phase 2 Rive where tilt animation fix has been applied (FM-440). ([#1599](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1599)) ([fa2bffd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fa2bffd5bdc636c0a47d3ccac9f6f3ee7325d910))
* update play button icon on start screen (FM-412) ([#1585](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1585)) ([deca760](https://github.com/curiouslearning/FeedTheMonsterJS/commit/deca760f36f1a7df62c8e7019b0d54e149360e9c))
* update play button icon on start screen (FM-412) ([#1588](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1588)) ([1917e36](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1917e36fac9114d341d782731de2ac939922b37c))
* update popup bg and buttons (FM-420) ([#1598](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1598)) ([8744832](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8744832875b7fe84b7f526190b05c338a2971618))
* update prompt text in gameplay screen (FM-413) ([#1586](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1586)) ([6542710](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6542710c0122c8b239890c43d1e9c5ae86dba121))
* update puzzle indicator in gameplay screen (FM-418) ([#1597](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1597)) ([efb4e31](https://github.com/curiouslearning/FeedTheMonsterJS/commit/efb4e31c4a73953b734dd4c951ae92eb72249bbd))
* update star icons in levelend scene (FM-421) ([#1591](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1591)) ([5225e60](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5225e6042fd09e1aee2bb06c3eac5854ed6557aa))
* update test file (FM-328) ([ea32a97](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ea32a979f3c8513385c37b209db0048134051727))
* update test file (FM-385) ([695971b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/695971b913881f8342e440ba4fb9a1b4a2bd57de))
* update test file and add new test case (FM-328) ([6c16ad1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6c16ad1709be75cc34ef67890de0cb0c41a7d8e2))
* update test file and use actual functions from the component for testing (FM-328) ([cbe1bed](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cbe1bed02e54fe37da7d6db8532026577fe73556))
* update test file initialize levelendscene (FM-328) ([3599500](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3599500bfc91bf51c7069b67edab8382b8103dd0))
* update webp files (fm-451) ([#1606](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1606)) ([eafcaab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eafcaab748d81c358ca84bd7da3396c0fd64aad1))
* Updated evolution offset top size, making it dynamic (FM-392). ([6e30892](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6e308927caf256edc19b765e0c3fcf98bbcb3f61))
* Updated rendered monster in start scene to an adult version (FM-455) ([#1611](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1611)) ([4cfede1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4cfede1f9c70d37635d122024da135066e2e4841))
* Updated Start Scene from canvas implementation to HTML. ([#1456](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1456)) ([c3d84b8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c3d84b88aa8f4f3a2ba00c95c078cea17055bdaf))
* Updated the phase 2 Rive (FM-392). ([#1584](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1584)) ([d94d9ec](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d94d9ecb4a3354c02c523873eb6458d2f3e19f8b))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([ed0a520](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ed0a520d6e7720272791873a9c6c9720a4b68df8))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([90e5d5c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/90e5d5c62b68d50524163d43664bbc2f70cac4bc))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([0c58382](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0c58382a6f1ad9e7e061413dc7ec3f40a2984397))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([53a9cad](https://github.com/curiouslearning/FeedTheMonsterJS/commit/53a9cad01a3aa4e3a20b28900aa60847cacb4264))


### Bug Fixes

* add a function to initialize rive monster component (FM-345) ([b4dcd0c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b4dcd0c4ffe05ba4fbf6a4b1eb5b96adc02c071a))
* add button dispose tests case (FM-328) ([4f3062d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4f3062dc808b2da436c889817db057deb9177fde))
* Add comment in timeout value (FM-341) ([be9587f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/be9587f1b1e5e9c357b9ec82ec0a81fa5760d9d4))
* add dispose (FM-345) ([687c154](https://github.com/curiouslearning/FeedTheMonsterJS/commit/687c15478710529ad332bbcbc420f489d68a18ca))
* add islastlevel in the game state service (FM-328) ([5ba870f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5ba870fb121978f30ed3dbfd2b2a2149c377564b))
* add rive in preload cache for offline fix (FM-330) ([#1425](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1425)) ([8403db1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8403db12890a787ad359b38b2f7fe98fe4f1fb83))
* add rive monster component test case (FM-345) ([e6482fa](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e6482fa8c808e6747c11ef8775de09f7aa293e2b))
* add timeout or delay before disposing the levelend scene (FM-421) ([#1600](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1600)) ([551532c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/551532c0e77f1026e114939abd4d2d3ec95902a8))
* add todo comment (FM-345) ([7b3ba35](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7b3ba35c1e1e922bfafe5b222fa113c3736022b2))
* adding todos for future improvements (FM-328) ([6f5020d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6f5020d30e5024e9c0bfaeb8dfc0878908fbc807))
* addressed PR comment (FM-345) ([cb822af](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cb822af86e26234ca4430c31f9ac819a16f5f1e6))
* adjust animation duration of stone to 1500ms (FM-345) ([#1506](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1506)) ([51b8853](https://github.com/curiouslearning/FeedTheMonsterJS/commit/51b88539bc64a6b83970a543a4451e83a94dd89e))
* adjust long text title in other language in FTM (FM-355) ([#1511](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1511)) ([4c5ac49](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4c5ac49ddde9b7f430e5b28fcdafd1e614eb0027))
* amharic rebuild ([6db2be3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6db2be31bbc78d83535261d9c856a1b0290ea3ba))
* animation celebration or sad in level end scene (FM-375) ([a9a6842](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a9a6842c5da62cc1ad4e2346f18fe35bad2a09ce))
* are you sure pop-up does not pause the game (FM-45) ([#1607](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1607)) ([75501d5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/75501d501109c7adb9b40f2753beab365f48ed85))
* assetlinks.json removed ([00b6375](https://github.com/curiouslearning/FeedTheMonsterJS/commit/00b637569e35c725030445bbb57b64f119d8bd98))
* audio drag issue when stone not loading (FM-313) ([#1437](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1437)) ([a38032a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a38032a40d5192f8a27f4aa99c4ca339edcb6f0b))
* back to idle state when new puzzle load (FM-345) ([32a59fd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/32a59fd0376c083dd8e46b184842813063c21801))
* bangla json ([eb7f82b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eb7f82bcfacdedbd66160ea963046edd7ddbdb73))
* bangla json ([#1416](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1416)) ([63a7126](https://github.com/curiouslearning/FeedTheMonsterJS/commit/63a71261f7185d4861631b087e005be69050d0ec))
* bangla rebuild & matchfirst fix ([728a918](https://github.com/curiouslearning/FeedTheMonsterJS/commit/728a918a9258bb15835acabaaeed2683e75bb45a))
* clean up nested if else in loadpuzzle (FM-341) ([baf35b3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/baf35b36137f4b6fb6c92fcc284ab8ce083a1de7))
* clean up nested if else in loadpuzzle (FM-341) ([9cc74ab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9cc74abb7e17549672a480be21c9d4789bede6bf))
* cr-229 prompt text alignment fix ([ea44f0f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ea44f0f9f7c694b490d92ddd227fc155cad200af))
* cr-249 arabic rebuild ([c1fa6a7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c1fa6a7eb1abc4b2ae7aeefc76e08c1ec1bbc2f9))
* feedback audio duration adjustment (FM-341) ([6fe953b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6fe953bddbdf2e493e9c3c876d81f5a5ff2fec4d))
* feedback audio issue in levelendscene (FM-341) ([#1455](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1455)) ([62567d5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/62567d57404618f10e58d7e21848234787d8b09a))
* feedback audio playing in levelendend scene (FM-341) ([#1447](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1447)) ([d34b82b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d34b82b7c2a98ec67ae506597d8a2c7c618ed8cc))
* feedback text when its too long (FM-341) ([aa64b09](https://github.com/curiouslearning/FeedTheMonsterJS/commit/aa64b09b82974cf98e2cd280dc9b99e7da025111))
* feedback title text and audio issues (FM-341) ([1774551](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1774551378f6dbd70667345a191d8a4b93f47805))
* feedthemonster.js file updated ([#1434](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1434)) ([b70d820](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b70d820f6cf79ac07e6cccb8fbc289cc85e147f8))
* fix button issues (FM-328) ([e72a0fc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e72a0fca293f2bedd605998f4dd44921e4f0c4d7))
* Fix delay loading of assets after FTM installation (FM-369). ([#1525](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1525)) ([00976e6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/00976e69a26d8a55c911e8313824f4e27f2d7b98))
* Fix for Cloud animation plays for every click on the screen (FM-352). ([#1489](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1489)) ([0c5bfc8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0c5bfc850855ecf988585f44d103595537b33859))
* Fixed black screen when start scene renders (FM-348). ([c373812](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c373812d771291ec57f2f7ae88ce81f5f922094b))
* Fixed issue on delay loading of assets after initial installation (FM-369) ([#1516](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1516)) ([aeb7672](https://github.com/curiouslearning/FeedTheMonsterJS/commit/aeb76727599d78b334bf31fec79853acd684da3b))
* Fixed Stones Not Dropping When User Taps on Monster (FM-383) ([#1523](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1523)) ([b3da4cd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b3da4cdce1c00a81b3cdb09531fe0e4f640f9f0b))
* Fixed the left stones from adjusting their original X position (FM-331). ([#1439](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1439)) ([18a89e7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/18a89e7215bb6feaeb108355935361df68c3a77d))
* Fm 267 Animation issues fixed on gameplay screen ([#1483](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1483)) ([5a1a77e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5a1a77eff76cef294dcf077069db30543ea09ea0)), closes [#1481](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1481)
* Fm 298 testcase and bug fixes ([#1423](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1423)) ([f98bcd3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f98bcd32f5b58b250476fd691aa45abc635bd1e0)), closes [#1402](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1402) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-336 Happy and sad reaction audios and animation not playing in level-end screen. ([#1430](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1430)) ([c0a48a3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c0a48a3a6cbe21a8f466f1da469cfbb841e73f9f))
* FM-337 In the level-end screen, the animation effect for the stars is not present. ([#1431](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1431)) ([7855e87](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7855e878d83a19664f26dd091333bb515bbedbfa))
* FM-338 & FM-298 Issue in the responsiveness of gameplay screen and overall app and converted the timer from image in canvas to Html css ([341546b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/341546b246912738db111e24910a4dc779936802))
* FM-338 & FM-298 Issue in the responsiveness of gameplay screen and overall app and converted the timer from image in canvas to Html css ([#1445](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1445)) ([9c53ed0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9c53ed029553dd72c5acefa456457f83f17a4e40)), closes [#1435](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1435) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-338 fixed the responsive issues on 800 x 1280px devices ([31cc60d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/31cc60d3fc5c3cf35909f502b99e1b276ad4ea0d))
* FM-338 Issue in the responsiveness of gameplay screen and overall app ([0fa16da](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0fa16dab6f16a8c928877a32b13933db392aeab0))
* FM-338 Issue in the responsiveness of gameplay screen and overall app ([70d27a5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/70d27a5604b479fe996bab32e274110880f0d0e5))
* FM-338 Issue in the responsiveness of gameplay screen and overall app. ([#1461](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1461)) ([48bc50b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/48bc50bea43c7dbcee53942c60f7239d64a69971)), closes [#1450](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1450) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-338 responsive changes ([366a048](https://github.com/curiouslearning/FeedTheMonsterJS/commit/366a04862266c92c5094cf3c430a750e02865c67))
* FM-338 Responsive issues fixed ([7252e55](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7252e5514a9ff5c152165070e07df709b44ee582))
* FM-338 Responsive issues fixed ([#1505](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1505)) ([a78a4ce](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a78a4ceacdd4391bc12ea34e9edd8e58db5903c3))
* FM-345 moving monster to rive monster component (FM-345) ([2b70b73](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2b70b7303c4d4193e0e22f735eb23bf10a2cb820))
* FM-353 fix pulse issue in level select scene (FM-353) ([#1481](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1481)) ([0289763](https://github.com/curiouslearning/FeedTheMonsterJS/commit/02897636a6192fbd29e6a28fc97a5bc6d7e4cf08))
* FM-409 Level replay adds up to the total accumulated stars ([#1574](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1574)) ([d349513](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d34951353b884b31b9fbe61ee03f6ea7f68598c0))
* FM-411 Happy animation not triggering on levelend screen fixed ([#1609](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1609)) ([39034b3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/39034b3a99821f4e9c6e4333fd7551b2ee9d718f))
* FM-417 clock should only run when the timer is running ([#1593](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1593)) ([5b1836c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5b1836c694bceb2eaaf51e96ddd2503d9c05c6c2))
* FM-449 some of the assets are not loading in offline mode like in the puzzle indicator and the stars in the level-end screen ([#1620](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1620)) ([6574dbf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6574dbf56367ee992353e7e914c2f39c5761a9c0))
* FM-453 build update ([#1605](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1605)) ([80a8861](https://github.com/curiouslearning/FeedTheMonsterJS/commit/80a8861654f97aac6414c7b9f6959c3288b963e9))
* FM-459 Phase 2 monster sad eyebrow for idle state fix ([#1622](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1622)) ([2a928b8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2a928b83e2a11cc77c0d8bac5185d37e753cf944))
* FM-489 Feedback audios are not playing in Australian English test build. ([#1655](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1655)) ([6adffa9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6adffa9c8f6252b66478ccfd6f189c6bd0d96b8e))
* FM-490 changed the url to point current directory ([#1654](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1654)) ([c9d67dc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c9d67dc65e4c1c2e980acfdadaf84c6cda1f9517))
* Hide dev button (FM-527). ([#1670](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1670)) ([28ba075](https://github.com/curiouslearning/FeedTheMonsterJS/commit/28ba07512b93f97799d10d05875b1ffb7d9015f4))
* hitbox issue ([#1533](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1533)) ([d7cb27a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d7cb27a2576271e922b0da1e1a0e6bcbe1e0cebb))
* images are draggable all over the screen (FM-344) ([#1446](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1446)) ([64e4579](https://github.com/curiouslearning/FeedTheMonsterJS/commit/64e4579289cc29551d4f2bc42bbd3026fa093666))
* In the pause pop-up the buttons are loading before the background image of the pop-up. (FM-351) ([#1477](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1477)) ([f222606](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f222606dd8a20c28a696c8ffe45239e87cea8360))
* Intro audio keeps on playing outside of the gameplay (FM-447) ([#1629](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1629)) ([a4d1e12](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a4d1e12ea78692267a5dbace96fc4c0fe16fdef4))
* issue on title in scene handler (FM-355) ([#1524](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1524)) ([a47dcb9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a47dcb92fd880f750e976287ef9d9836faa52342))
* issue with the placement in the cta in levelend scene (FM-400) ([#1594](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1594)) ([f45ae70](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f45ae705d24cc285f91f208dace0fb5e47fe0288))
* lag issues when playing 3 consecutive levels (FM-354) ([#1488](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1488)) ([16bbb38](https://github.com/curiouslearning/FeedTheMonsterJS/commit/16bbb38f9c3e0763906e3ce537cc259a354fb76e))
* lag stone issue when playing 3 or more levels (FM-354) ([#1503](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1503)) ([8a62469](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8a62469925c175ecadddea58e06605db59f7c880))
* letter spacing in RTL languages (FM-463) ([#1641](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1641)) ([09c592e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/09c592ebbc4aa9f5728cd0ec10948bda9afbde12))
* levelend-scene test file (FM-328) ([826639e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/826639eac8a58fa42e9c6098147cf831d9914c89))
* matchfirst level updated for languages ([71d66c9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/71d66c9dfc17dfa4763196a0f179244411f00de3))
* monster animation does not go idle state once puzzle is completed (FM-345) ([edc59b2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/edc59b248e8cabbb045977ab61b4ddec5401bced))
* moving some functions from monster to rivemonster component (FM-345) ([91c551d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/91c551df71fd6b608c37aa99dc88f7b67c8a1c92))
* next button issue reloading (FM-340) ([#1442](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1442)) ([5356e6b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5356e6b79edd4ef9072ad6cebfc5df20b706a594))
* Next, Retry button issues and double blick stacking issue when pressing the button (FM-328) ([b33ae1f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b33ae1f4e2286fe39f9c966e1f9ca29e295dbb01))
* only activate pulse in last level if the star is less than 2 (FM-353) ([#1484](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1484)) ([b12bd73](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b12bd73499392693e8f4f534746e50a6c2846dcf))
* popup button issues (FM-342) ([#1459](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1459)) ([050f601](https://github.com/curiouslearning/FeedTheMonsterJS/commit/050f6010072931694d633245827c8283b43d41cb))
* Predevelop build with change in delay to switch screen ([c190bdd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c190bddca5b40d6c1929371b20d7faa8443475db))
* prompt alignment in other language (Fm-463) ([#1639](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1639)) ([2cf9e23](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2cf9e235ff40ed69919ecd60d3ac40d73d4435f1))
* remove console log (FM-385) ([b98fb0f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b98fb0f38b55ed0be96adfc087fee3f36db0a9ac))
* remove console log in the callevolution function ([10e41e3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/10e41e3a9586961fec73ba1ca382603e36fc919f))
* remove console logs (FM-328) ([e9f7fb1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e9f7fb185ec0567bc664ddbf59ea2b64615227e7))
* remove highlight on play button from prompt when pressed (FM-463) ([#1635](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1635)) ([fc82ff4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fc82ff40973b017db88b8f5f4a3731aa0fe742a5))
* remove the button css styling in css file (FM-355) ([#1527](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1527)) ([1d140d9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1d140d919040cd147969e46dfa69b78f811787a8))
* removed console log (FM-345) ([2d49b18](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2d49b18ef76e7d5141f442aa837c9740f43be456))
* revert global variables (FM-328) ([42ff125](https://github.com/curiouslearning/FeedTheMonsterJS/commit/42ff12567e35d57d92bd70510b9d8c2d87b0fc30))
* Reverted back the original implementation for minY (FM-441) ([#1628](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1628)) ([6d4fc5e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6d4fc5e054e394688b1290144d2bd9b6dd496c48))
* service-worker update only (FM-330) ([#1424](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1424)) ([70b4766](https://github.com/curiouslearning/FeedTheMonsterJS/commit/70b476634561efac16848a7d2ba537b2776d646e))
* Stacking volume issue in pause button (FM-329) ([#1421](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1421)) ([7299d68](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7299d687fd806d6f221f83cbc37b1ff01d7ded04))
* stone and prompt overlap issue (Fm-463) ([#1637](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1637)) ([8afca45](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8afca45630323a32f41d9989c8e043d91dee9a2a))
* stone overlaps in egg monster (FM-365) ([#1519](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1519)) ([a37ec82](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a37ec821e83d2ebe71ff0c03e21504ee76d30510))
* stuck when repeatedly click on the buttons in pause popup ([#1444](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1444)) ([dd5226d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/dd5226deba7419402448be0262fbfcb156f7f86f))
* tamil build ([31bfe51](https://github.com/curiouslearning/FeedTheMonsterJS/commit/31bfe5115508ccb6dc353d33174d010673b1efea))
* text in prompt bg (Fm-457) ([#1626](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1626)) ([8add18a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8add18a77f13b562f94197c291747d45b3f737fc))
* the issue with the pulse effect of prompt bg and highlight issue (FM-457) ([#1630](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1630)) ([d635894](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d63589439c6f1649754a9d136e0671c69b978eb6))
* The monster animation does not go to idle state once the puzzle is completed (FM-345) ([659325e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/659325eaeda6c5cdacfe0e38e9b7d01a33718afe))
* The monster animation does not go to idle state once the puzzle is completed (FM-345) ([05b9a67](https://github.com/curiouslearning/FeedTheMonsterJS/commit/05b9a67f4311a8ef18655c0a0d9513c9512b7d71))
* the prompt text highlighting when it has more than 1 or more characters in foilstones (FM-463) ([#1643](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1643)) ([9386487](https://github.com/curiouslearning/FeedTheMonsterJS/commit/938648731231f40d6d151717bf03e59cc7188114))
* update build files (FM-375) ([584e20f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/584e20f3191ca64e5cba3fdeee13ef46c79fb8de))
* update build folder (FM-353) ([#1482](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1482)) ([071b47f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/071b47f7f85b6275942cb90c0f6d3acfee4f2cc2))
* updated test cases (FM-341) ([19ccb68](https://github.com/curiouslearning/FeedTheMonsterJS/commit/19ccb68e7c6fbf92847fc508980b5a7aec8eeb40))
* using DAO for states (FM-328) ([eeb7bce](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eeb7bce64ae45f8f2d73f0e77249d505572ca76e))
* version update ([#1458](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1458)) ([7dcd4b5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7dcd4b5576fcab3d4eb7d8c1565ef014c2fa4a1e))

## [1.0.41](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.39...1.0.41) (2025-05-08)


### Features

* add additional minor changes in button components (FM-296) ([9409b8a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9409b8a7de69ec309af9d216cf96f7aa3305f85b))
* add additional notes (FM-296) ([a81c326](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a81c32639580b66a39d92313b7b123ee801595d9))
* add comment to the function as well (FM-379) ([f696310](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f696310800f3436e31181c632adb249f0f57865c))
* Add screen transition (routing) analytics and event handling on the Start Scene (FM-291). ([#1460](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1460)) ([2f15ea5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2f15ea539ce493f1cd0a9a863d67281d12dca31c))
* Add SFX to evolution scene (FM-386) ([#1570](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1570)) ([d7d79b9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d7d79b90028787c414508d98a6abf10c79ac010c))
* add some notes to check after popup is implemented (FM-296) ([4cb651c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4cb651c7551a96923c3dd33490e955e6bd28e7e6))
* Added background evolution for different monster phases. ([c0b2119](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c0b2119e6fb1c1b9d2f62ddfe2d2f8c1b96fed2a))
* Added comments to explain the purpose of the method setRiveMinYAdjustment (fm-394). ([a9fb8a0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a9fb8a0e55f1d4b97f7cdc7c3f61b76890b224bc))
* Added evolution 2 in FTM (FM-399). ([#1577](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1577)) ([d909fab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d909fabc242f824c05de851c3882721680d425dd))
* Added new Phase 2 rive asset and removed the manual play of idle in gameplay-scene (fm-392). ([c2bfcde](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c2bfcdea07005ad68c9e594ac2cbef6245f294ae))
* Added new Phase 2 rive asset and removed the manual play of idle in gameplay-scene (fm-392). ([6a68629](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6a68629ef8a2bd450e2489ed0f5f4364fe4556eb))
* Added Rive Chew animation to Spit and Sad animation flow of Gameplay-scene (FM-432) ([#1589](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1589)) ([551e51d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/551e51d9b055f78cd885479059e8c7aca47a52e4))
* Added Rive Chew animation to Spit and Sad animation flow of Gameplay-scene (FM-432) UPDATED ([#1590](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1590)) ([800deaf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/800deaf4a5ae1b06bd1c742db5efb6d73afa37a8))
* added small jsdoc to moveCanvasUpOrDown functionality (FM-379) ([df2824d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/df2824d8410146faef3394a800d6105c6b9591b7))
* Added swoosh and poof sound effects during Rive evolution animation (FM-439 and FM-431). ([#1603](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1603)) ([ae6d0ab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ae6d0ab77a79ce224d1c7676f31b065aefd49fbc))
* adjust background elements and fix tab issues and updated the stone drop coordinates (FM-295) ([#1389](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1389)) ([2c7a141](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2c7a141eb44294cdf5ba6a890193c0671538787c))
* Adjust the position of the text-prompt in mid and small screen devices (fm-457) ([#1623](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1623)) ([120d882](https://github.com/curiouslearning/FeedTheMonsterJS/commit/120d88203786b9282d61de7fc85fc54303881f3c))
* Adjusted Stone Positions to avoid overlapping on Rive Monster ([#1399](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1399)) ([de8f62d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/de8f62dcdebc098e96ba085c83d10be0295af446))
* Adjusted the hitbox coordinates of where the stones should be dropped (FM-266). ([#1411](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1411)) ([db9e902](https://github.com/curiouslearning/FeedTheMonsterJS/commit/db9e9029581f5ff4c433f4f870f46a1a4590c246))
* animation draw simpler approach (FM-328) ([082f190](https://github.com/curiouslearning/FeedTheMonsterJS/commit/082f190b69ff02388dda1c4f609988ed8e1e0eab))
* applied additional changes from PR change request (FM-296) ([1401da7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1401da75acf9f3c70dc64d221c1424f8dcd917c8))
* apply additional changes (FM-328) ([216fcd6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/216fcd6a30bc9751ccec16aa08e90e2fc5170516))
* BasePopupComponent class implementation (FM-297) ([#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370)) ([e9671c3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e9671c3dd2f0499c515710bf19ab4424815570ad))
* Build folder update for FM-409 ([#1575](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1575)) ([928a60f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/928a60f9ad1f3026e6b9350431c96f516e9bcd2d))
* change placement of CTAs in levelend screen (FM-400) ([#1583](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1583)) ([7b1ca6a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7b1ca6ab2ac2989f4772d23cde3ffc5523c345bf))
* changing level buttons id name (FM-328) ([ff5c54c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ff5c54ca7761fd0a2677810be9918e9a62227a78))
* Code clean up and addressed review feedbacks (FM-375). ([d3923a4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d3923a4f953786cb011063f1556ac23dbb01e310))
* converting prompt text canvas to html (FM-463) ([#1634](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1634)) ([01e4d2c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/01e4d2c7ee875fb47ad2e20b4c8a37c06974f10a))
* Create a BaseButtonComponent to handle dynamic button UI and functionality (FM-289) ([#1395](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1395)) ([8554731](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8554731be11c99b02e31d58979dfe7d5dd51844a))
* Created a reusable component named BaseTutorialComponent (FM-481). ([#1642](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1642)) ([cb53154](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cb53154c01eecfbdb71e97f0f2762edfe0681a4f))
* fade in and out animation effect for the evolution animation (FM-385) ([41fdcda](https://github.com/curiouslearning/FeedTheMonsterJS/commit/41fdcdae985a4da719f2e11a8064e21bc1c7a64d))
* Fm 298 & FM 310 Refactor the Timer and  Clock Timer from Canvas to HTML  ([#1420](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1420)) ([d514234](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d514234a1ec078027b7ba7a7b5dfa57794a1e786)), closes [#1402](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1402) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-285 Game State Service Implementation ([#1382](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1382)) ([5cf24e8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5cf24e80a6e6a3fe14c873f30510f5eb56c6f987))
* FM-290 & FM-263 Added Common RiveMonsterComponent and Experimented Implementing Multiple canvases to check Rive Interactions. ([#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374)) ([ed163fc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ed163fc7cade6a08738672067e99243bfc0e6519)), closes [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-301 Refactor the End Scene UI from canvas to HTML, using background via BackgroundComponent & Rive Monster Component to load the Rive monster. ([#1394](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1394)) ([40c44e1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/40c44e1bf1722b388efcc490268a46a80507bfed))
* FM-302 Create the Level End Scene UI in HTML, supporting DOM ma… ([#1397](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1397)) ([76c9c03](https://github.com/curiouslearning/FeedTheMonsterJS/commit/76c9c035fb115b4b872708b6f19a0e9b6ad0bc3f))
* FM-389 Evolution animation and egg phase 1 monster aligned with proper layout implementation ([#1557](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1557)) ([ecc6ca3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ecc6ca39bc43cf56dd6a9882e7175d1eee0dfa4b))
* FM-411 FTM adult stage of magnet monster phase 4 implementation  ([#1596](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1596)) ([5a3653b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5a3653bcf8f4ad3263490d4bcda578ab4b1abf00))
* FM-417 New "clock" icon in gameplay screen ([#1582](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1582)) ([0b65e31](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0b65e31f9403f4eee0c86be8c7c2ac1c8f1cee1c))
* FM-427 Feedback font text outline changes to accommodate new backgrounds ([#1576](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1576)) ([6502543](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6502543c7e25fb7e2a88891446fb0e5b4aa6c3d0))
* FM-449 & FM-413 Manage all the assets format from .webp to svg & New text prompt icon in gameplay screen ([#1601](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1601)) ([f4ba2ca](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f4ba2cad544189d2b22eb0375837d84e151dd329))
* FM-453 Update asset for the previous/ back page button ([#1604](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1604)) ([6da1d95](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6da1d952a0b7530342966ab3fb490109fd9a21ec))
* FM-465 Fixing Pixelation Issues on Canvas (HTML) Using Device Pixel Ratio (DPR) ([#1638](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1638)) ([af7bf65](https://github.com/curiouslearning/FeedTheMonsterJS/commit/af7bf659a19aa76c77838d80cbcb7f0ee54f5421))
* Implemented Game-Settings and made adjustments to fully utilize Game-Settings and Game-State services (FM-390) ([#1550](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1550)) ([5d9e42b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5d9e42bdc784740058b78f0cb5a1f8754dc767f6))
* improve buttoncallbackfn (FM-328) ([3087c8e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3087c8eead19f863a767560ac61f908055607475))
* integrated feaeture flags ([dca3d89](https://github.com/curiouslearning/FeedTheMonsterJS/commit/dca3d899702d02d1683ee3c204e28e9731e55042))
* integrated google typescript style (FM-306) ([#1392](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1392)) ([ad987d5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ad987d5118b4e6aa8e18bf38635bf27d18d20bb9))
* Logic for showing evolution animation scene and updating evolution status in game settings (FM-380) ([#1554](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1554)) ([72169ff](https://github.com/curiouslearning/FeedTheMonsterJS/commit/72169ff6e6266f0aa69e7f5c4f39d9244a6c138e))
* making animation draw one liner approach (FM-328) ([e89ddf0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e89ddf07007f36ed24901c53a4251fa14ffcd943))
* monster evolution animation in level end scene (FM-379) ([#1547](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1547)) ([2607cc3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2607cc3b2e64337846370b48a01809f2a912c0cd))
* move click button animate in code ([00f5b94](https://github.com/curiouslearning/FeedTheMonsterJS/commit/00f5b943c9607e4d3222f78310afc419efd31dc9))
* pause the timer clock animation when the game is paused (Fm-448) ([#1614](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1614)) ([6241fda](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6241fdade3cf71aba90218cfea579ac5bf0af188))
* Reduced delay of reloading the puzzle and switching from gameplay to levelend (FM-434) ([#1592](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1592)) ([beec4cd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/beec4cd9e0ac3af349e1cc0618fc6cb7e2dd116d))
* Refactor all the buttons on Level End screen from canvas to HTML using the BaseButton Component and Game state Service (FM-328) ([8e51b72](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8e51b724c79a013db59c5f84dc5e06cd4a5d0a7d))
* Refactor ConfirmPopupComponent to use Html (FM-315) ([#1418](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1418)) ([edd744f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/edd744fed07c5019a6d1da9da16fdeb88c21b5bd))
* refactor pause popup component to use html (FM-314) ([#1412](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1412)) ([1f53241](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1f5324175e7feebab855f164db958deb8fadfff5))
* Refactor the Gameplay UI from canvas to HTML, using multiple/dynamic backgrounds via BackgroundComponent (FM-295) ([#1386](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1386)) ([e5e96cf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e5e96cfc8214b1d48bb40b3f6cbecd650486bb70))
* Refactor the Level Indicator from Canvas to HTML (FM-311) ([#1419](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1419)) ([597ec54](https://github.com/curiouslearning/FeedTheMonsterJS/commit/597ec54090a4088c205a3d4096f525af6eeeae99))
* Refactoring FTM gameplay from canvas to HTML ([#1402](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1402)) ([60812dc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/60812dc6370a91f936377a2bef0d351d3f4affbf)), closes [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* remove comment code (FM-379) ([b6c6306](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b6c63061376ce992b9d4bcf0b933e1a78371a13d))
* remove console log (FM-296) ([58b3a2d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/58b3a2d59855d8b7ee01720bcf8b26c010239148))
* remove consoles (FM-296) ([6600638](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6600638bf8765c1a284940030c2a4dfe8081d04c))
* remove unused code (FM-296) ([b83a0a0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b83a0a0f27a037ab11fd29c0930a27ca29dd8498))
* remove unused file (Fm-460) ([#1636](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1636)) ([abd89dd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/abd89dd28464725a7e792aa01b055606380105aa))
* remove unused imports (FM-328) ([402fb53](https://github.com/curiouslearning/FeedTheMonsterJS/commit/402fb536cefd400d008128e3e0ced289fc1b738e))
* removed console log. ([3effc9f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3effc9ff6cdc53bc80a1a10e1eb63ebe1670afde))
* Renamed methods in phases-background.ts ([859818e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/859818ed0ad6cb83d8c5a0e51415675c68f18635))
* revert file (FM-328) ([e264bd3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e264bd389e754765aea95f2d4fbd0aa12369881f))
* revert some code (FM-296) ([911b867](https://github.com/curiouslearning/FeedTheMonsterJS/commit/911b86708ec0aebffcad52bf4bdd37561d52192e))
* scale adjustments when click (FM-296) ([5b1ae33](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5b1ae3397f150fe014c4e6b65550081832b3a9b2))
* Scene-Handler Refactor (FM-300) ([#1393](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1393)) ([97f9ae7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/97f9ae7be491a7b73d1e2283987492c1f02c01b0))
* Separate Feedback Audio Logic from stone-handler (FM-485) ([#1644](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1644)) ([a179178](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a1791785a8b71c2c176bd491a4cdba6ee9b73528))
* Standardize local dev env (FM-305) ([#1388](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1388)) ([df0e52c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/df0e52c5b8b18438cdcb8959676516d6731429b4))
* unit test integration with config and initial spec file ([#1398](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1398)) ([1dc38a8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1dc38a8d6b84df53aa2a416051ed4c5f7539088a))
* update button icons in the levelend screen (Fm-413) ([#1595](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1595)) ([0d50765](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0d507651713d8517c08f911a67883eca47688afa))
* update canvas position to CANVAS_Z_INDEX_MAP (MF-385) ([595d6cc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/595d6cc46deb58f8b3f76312d0ea64b01b51f53d))
* update evolution rive file (FM-379) ([d045d5f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d045d5f1f0267186f4f792da515d973a093eeb85))
* update pause button in gameplay screen (FM-419) ([#1587](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1587)) ([102e3d4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/102e3d4b3c2abcc2dd891a2260cbdef2b4fbb2bf))
* update pause-button component (FM-296) ([5ed5601](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5ed5601157d4be000528758aa7705390205c86ea))
* Update Phase 1 magnet monster Rive file to fit new standard (fm-394). ([6930106](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6930106f6611b61d08de2474f862cbae0439533d))
* Update Phase 2 Rive where tilt animation fix has been applied (FM-440). ([#1599](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1599)) ([fa2bffd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fa2bffd5bdc636c0a47d3ccac9f6f3ee7325d910))
* update play button icon on start screen (FM-412) ([#1585](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1585)) ([deca760](https://github.com/curiouslearning/FeedTheMonsterJS/commit/deca760f36f1a7df62c8e7019b0d54e149360e9c))
* update play button icon on start screen (FM-412) ([#1588](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1588)) ([1917e36](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1917e36fac9114d341d782731de2ac939922b37c))
* update popup bg and buttons (FM-420) ([#1598](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1598)) ([8744832](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8744832875b7fe84b7f526190b05c338a2971618))
* update prompt text in gameplay screen (FM-413) ([#1586](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1586)) ([6542710](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6542710c0122c8b239890c43d1e9c5ae86dba121))
* update puzzle indicator in gameplay screen (FM-418) ([#1597](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1597)) ([efb4e31](https://github.com/curiouslearning/FeedTheMonsterJS/commit/efb4e31c4a73953b734dd4c951ae92eb72249bbd))
* update star icons in levelend scene (FM-421) ([#1591](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1591)) ([5225e60](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5225e6042fd09e1aee2bb06c3eac5854ed6557aa))
* update test file (FM-328) ([ea32a97](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ea32a979f3c8513385c37b209db0048134051727))
* update test file (FM-385) ([695971b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/695971b913881f8342e440ba4fb9a1b4a2bd57de))
* update test file and add new test case (FM-328) ([6c16ad1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6c16ad1709be75cc34ef67890de0cb0c41a7d8e2))
* update test file and use actual functions from the component for testing (FM-328) ([cbe1bed](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cbe1bed02e54fe37da7d6db8532026577fe73556))
* update test file initialize levelendscene (FM-328) ([3599500](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3599500bfc91bf51c7069b67edab8382b8103dd0))
* update webp files (fm-451) ([#1606](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1606)) ([eafcaab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eafcaab748d81c358ca84bd7da3396c0fd64aad1))
* Updated evolution offset top size, making it dynamic (FM-392). ([6e30892](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6e308927caf256edc19b765e0c3fcf98bbcb3f61))
* Updated rendered monster in start scene to an adult version (FM-455) ([#1611](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1611)) ([4cfede1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4cfede1f9c70d37635d122024da135066e2e4841))
* Updated Start Scene from canvas implementation to HTML. ([#1456](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1456)) ([c3d84b8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c3d84b88aa8f4f3a2ba00c95c078cea17055bdaf))
* Updated the phase 2 Rive (FM-392). ([#1584](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1584)) ([d94d9ec](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d94d9ecb4a3354c02c523873eb6458d2f3e19f8b))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([ed0a520](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ed0a520d6e7720272791873a9c6c9720a4b68df8))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([90e5d5c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/90e5d5c62b68d50524163d43664bbc2f70cac4bc))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([0c58382](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0c58382a6f1ad9e7e061413dc7ec3f40a2984397))
* Use the BaseButtonComponent to manage button UI and functionality (FM-296) ([53a9cad](https://github.com/curiouslearning/FeedTheMonsterJS/commit/53a9cad01a3aa4e3a20b28900aa60847cacb4264))


### Bug Fixes

* add a function to initialize rive monster component (FM-345) ([b4dcd0c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b4dcd0c4ffe05ba4fbf6a4b1eb5b96adc02c071a))
* add button dispose tests case (FM-328) ([4f3062d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4f3062dc808b2da436c889817db057deb9177fde))
* Add comment in timeout value (FM-341) ([be9587f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/be9587f1b1e5e9c357b9ec82ec0a81fa5760d9d4))
* add dispose (FM-345) ([687c154](https://github.com/curiouslearning/FeedTheMonsterJS/commit/687c15478710529ad332bbcbc420f489d68a18ca))
* add islastlevel in the game state service (FM-328) ([5ba870f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5ba870fb121978f30ed3dbfd2b2a2149c377564b))
* add rive in preload cache for offline fix (FM-330) ([#1425](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1425)) ([8403db1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8403db12890a787ad359b38b2f7fe98fe4f1fb83))
* add rive monster component test case (FM-345) ([e6482fa](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e6482fa8c808e6747c11ef8775de09f7aa293e2b))
* add timeout or delay before disposing the levelend scene (FM-421) ([#1600](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1600)) ([551532c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/551532c0e77f1026e114939abd4d2d3ec95902a8))
* add todo comment (FM-345) ([7b3ba35](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7b3ba35c1e1e922bfafe5b222fa113c3736022b2))
* adding todos for future improvements (FM-328) ([6f5020d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6f5020d30e5024e9c0bfaeb8dfc0878908fbc807))
* addressed PR comment (FM-345) ([cb822af](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cb822af86e26234ca4430c31f9ac819a16f5f1e6))
* adjust animation duration of stone to 1500ms (FM-345) ([#1506](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1506)) ([51b8853](https://github.com/curiouslearning/FeedTheMonsterJS/commit/51b88539bc64a6b83970a543a4451e83a94dd89e))
* adjust long text title in other language in FTM (FM-355) ([#1511](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1511)) ([4c5ac49](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4c5ac49ddde9b7f430e5b28fcdafd1e614eb0027))
* amharic rebuild ([6db2be3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6db2be31bbc78d83535261d9c856a1b0290ea3ba))
* animation celebration or sad in level end scene (FM-375) ([a9a6842](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a9a6842c5da62cc1ad4e2346f18fe35bad2a09ce))
* are you sure pop-up does not pause the game (FM-45) ([#1607](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1607)) ([75501d5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/75501d501109c7adb9b40f2753beab365f48ed85))
* assetlinks.json removed ([00b6375](https://github.com/curiouslearning/FeedTheMonsterJS/commit/00b637569e35c725030445bbb57b64f119d8bd98))
* audio drag issue when stone not loading (FM-313) ([#1437](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1437)) ([a38032a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a38032a40d5192f8a27f4aa99c4ca339edcb6f0b))
* back to idle state when new puzzle load (FM-345) ([32a59fd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/32a59fd0376c083dd8e46b184842813063c21801))
* bangla ([0f1649f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0f1649f9abd7af977a4ce95fc12b4730f916b047))
* bangla build folder ([d451862](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d451862a513f3f14507384272ae5f3c495be02f1))
* bangla json ([eb7f82b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eb7f82bcfacdedbd66160ea963046edd7ddbdb73))
* bangla json ([#1416](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1416)) ([63a7126](https://github.com/curiouslearning/FeedTheMonsterJS/commit/63a71261f7185d4861631b087e005be69050d0ec))
* bangla rebuild & matchfirst fix ([728a918](https://github.com/curiouslearning/FeedTheMonsterJS/commit/728a918a9258bb15835acabaaeed2683e75bb45a))
* clean up nested if else in loadpuzzle (FM-341) ([baf35b3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/baf35b36137f4b6fb6c92fcc284ab8ce083a1de7))
* clean up nested if else in loadpuzzle (FM-341) ([9cc74ab](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9cc74abb7e17549672a480be21c9d4789bede6bf))
* cr-229 prompt text alignment fix ([ea44f0f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ea44f0f9f7c694b490d92ddd227fc155cad200af))
* cr-249 arabic rebuild ([c1fa6a7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c1fa6a7eb1abc4b2ae7aeefc76e08c1ec1bbc2f9))
* farsi build folder ([8d9c66f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8d9c66fc61f6f74393abf87303add425117ca7da))
* farsi rebuild ([b0df37a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b0df37ae7d98485db7c338f2a55518a229b29b39))
* farsi updated ([6e66a63](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6e66a63ce9028cb4484a79a8ae4a4b5cbc4a148d))
* feedback audio duration adjustment (FM-341) ([6fe953b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6fe953bddbdf2e493e9c3c876d81f5a5ff2fec4d))
* feedback audio issue in levelendscene (FM-341) ([#1455](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1455)) ([62567d5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/62567d57404618f10e58d7e21848234787d8b09a))
* feedback audio playing in levelendend scene (FM-341) ([#1447](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1447)) ([d34b82b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d34b82b7c2a98ec67ae506597d8a2c7c618ed8cc))
* feedback text when its too long (FM-341) ([aa64b09](https://github.com/curiouslearning/FeedTheMonsterJS/commit/aa64b09b82974cf98e2cd280dc9b99e7da025111))
* feedback title text and audio issues (FM-341) ([1774551](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1774551378f6dbd70667345a191d8a4b93f47805))
* feedthemonster.js file updated ([#1434](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1434)) ([b70d820](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b70d820f6cf79ac07e6cccb8fbc289cc85e147f8))
* fix button issues (FM-328) ([e72a0fc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e72a0fca293f2bedd605998f4dd44921e4f0c4d7))
* Fix delay loading of assets after FTM installation (FM-369). ([#1525](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1525)) ([00976e6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/00976e69a26d8a55c911e8313824f4e27f2d7b98))
* Fix for Cloud animation plays for every click on the screen (FM-352). ([#1489](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1489)) ([0c5bfc8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0c5bfc850855ecf988585f44d103595537b33859))
* Fixed black screen when start scene renders (FM-348). ([c373812](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c373812d771291ec57f2f7ae88ce81f5f922094b))
* Fixed issue on delay loading of assets after initial installation (FM-369) ([#1516](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1516)) ([aeb7672](https://github.com/curiouslearning/FeedTheMonsterJS/commit/aeb76727599d78b334bf31fec79853acd684da3b))
* Fixed Stones Not Dropping When User Taps on Monster (FM-383) ([#1523](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1523)) ([b3da4cd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b3da4cdce1c00a81b3cdb09531fe0e4f640f9f0b))
* Fixed the left stones from adjusting their original X position (FM-331). ([#1439](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1439)) ([18a89e7](https://github.com/curiouslearning/FeedTheMonsterJS/commit/18a89e7215bb6feaeb108355935361df68c3a77d))
* Fm 267 Animation issues fixed on gameplay screen ([#1483](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1483)) ([5a1a77e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5a1a77eff76cef294dcf077069db30543ea09ea0)), closes [#1481](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1481)
* Fm 298 testcase and bug fixes ([#1423](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1423)) ([f98bcd3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f98bcd32f5b58b250476fd691aa45abc635bd1e0)), closes [#1402](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1402) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-336 Happy and sad reaction audios and animation not playing in level-end screen. ([#1430](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1430)) ([c0a48a3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c0a48a3a6cbe21a8f466f1da469cfbb841e73f9f))
* FM-337 In the level-end screen, the animation effect for the stars is not present. ([#1431](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1431)) ([7855e87](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7855e878d83a19664f26dd091333bb515bbedbfa))
* FM-338 & FM-298 Issue in the responsiveness of gameplay screen and overall app and converted the timer from image in canvas to Html css ([341546b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/341546b246912738db111e24910a4dc779936802))
* FM-338 & FM-298 Issue in the responsiveness of gameplay screen and overall app and converted the timer from image in canvas to Html css ([#1445](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1445)) ([9c53ed0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9c53ed029553dd72c5acefa456457f83f17a4e40)), closes [#1435](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1435) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-338 fixed the responsive issues on 800 x 1280px devices ([31cc60d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/31cc60d3fc5c3cf35909f502b99e1b276ad4ea0d))
* FM-338 Issue in the responsiveness of gameplay screen and overall app ([0fa16da](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0fa16dab6f16a8c928877a32b13933db392aeab0))
* FM-338 Issue in the responsiveness of gameplay screen and overall app ([70d27a5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/70d27a5604b479fe996bab32e274110880f0d0e5))
* FM-338 Issue in the responsiveness of gameplay screen and overall app. ([#1461](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1461)) ([48bc50b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/48bc50bea43c7dbcee53942c60f7239d64a69971)), closes [#1450](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1450) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* FM-338 responsive changes ([366a048](https://github.com/curiouslearning/FeedTheMonsterJS/commit/366a04862266c92c5094cf3c430a750e02865c67))
* FM-338 Responsive issues fixed ([7252e55](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7252e5514a9ff5c152165070e07df709b44ee582))
* FM-338 Responsive issues fixed ([#1505](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1505)) ([a78a4ce](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a78a4ceacdd4391bc12ea34e9edd8e58db5903c3))
* FM-345 moving monster to rive monster component (FM-345) ([2b70b73](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2b70b7303c4d4193e0e22f735eb23bf10a2cb820))
* FM-353 fix pulse issue in level select scene (FM-353) ([#1481](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1481)) ([0289763](https://github.com/curiouslearning/FeedTheMonsterJS/commit/02897636a6192fbd29e6a28fc97a5bc6d7e4cf08))
* FM-409 Level replay adds up to the total accumulated stars ([#1574](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1574)) ([d349513](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d34951353b884b31b9fbe61ee03f6ea7f68598c0))
* FM-411 Happy animation not triggering on levelend screen fixed ([#1609](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1609)) ([39034b3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/39034b3a99821f4e9c6e4333fd7551b2ee9d718f))
* FM-417 clock should only run when the timer is running ([#1593](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1593)) ([5b1836c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5b1836c694bceb2eaaf51e96ddd2503d9c05c6c2))
* FM-449 some of the assets are not loading in offline mode like in the puzzle indicator and the stars in the level-end screen ([#1620](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1620)) ([6574dbf](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6574dbf56367ee992353e7e914c2f39c5761a9c0))
* FM-453 build update ([#1605](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1605)) ([80a8861](https://github.com/curiouslearning/FeedTheMonsterJS/commit/80a8861654f97aac6414c7b9f6959c3288b963e9))
* FM-459 Phase 2 monster sad eyebrow for idle state fix ([#1622](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1622)) ([2a928b8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2a928b83e2a11cc77c0d8bac5185d37e753cf944))
* hitbox issue ([#1533](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1533)) ([d7cb27a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d7cb27a2576271e922b0da1e1a0e6bcbe1e0cebb))
* images are draggable all over the screen (FM-344) ([#1446](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1446)) ([64e4579](https://github.com/curiouslearning/FeedTheMonsterJS/commit/64e4579289cc29551d4f2bc42bbd3026fa093666))
* In the pause pop-up the buttons are loading before the background image of the pop-up. (FM-351) ([#1477](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1477)) ([f222606](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f222606dd8a20c28a696c8ffe45239e87cea8360))
* Intro audio keeps on playing outside of the gameplay (FM-447) ([#1629](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1629)) ([a4d1e12](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a4d1e12ea78692267a5dbace96fc4c0fe16fdef4))
* issue on title in scene handler (FM-355) ([#1524](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1524)) ([a47dcb9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a47dcb92fd880f750e976287ef9d9836faa52342))
* issue with the placement in the cta in levelend scene (FM-400) ([#1594](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1594)) ([f45ae70](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f45ae705d24cc285f91f208dace0fb5e47fe0288))
* lag issues when playing 3 consecutive levels (FM-354) ([#1488](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1488)) ([16bbb38](https://github.com/curiouslearning/FeedTheMonsterJS/commit/16bbb38f9c3e0763906e3ce537cc259a354fb76e))
* lag stone issue when playing 3 or more levels (FM-354) ([#1503](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1503)) ([8a62469](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8a62469925c175ecadddea58e06605db59f7c880))
* letter spacing in RTL languages (FM-463) ([#1641](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1641)) ([09c592e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/09c592ebbc4aa9f5728cd0ec10948bda9afbde12))
* levelend-scene test file (FM-328) ([826639e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/826639eac8a58fa42e9c6098147cf831d9914c89))
* matchfirst level updated for languages ([71d66c9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/71d66c9dfc17dfa4763196a0f179244411f00de3))
* monster animation does not go idle state once puzzle is completed (FM-345) ([edc59b2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/edc59b248e8cabbb045977ab61b4ddec5401bced))
* moving some functions from monster to rivemonster component (FM-345) ([91c551d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/91c551df71fd6b608c37aa99dc88f7b67c8a1c92))
* next button issue reloading (FM-340) ([#1442](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1442)) ([5356e6b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/5356e6b79edd4ef9072ad6cebfc5df20b706a594))
* Next, Retry button issues and double blick stacking issue when pressing the button (FM-328) ([b33ae1f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b33ae1f4e2286fe39f9c966e1f9ca29e295dbb01))
* only activate pulse in last level if the star is less than 2 (FM-353) ([#1484](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1484)) ([b12bd73](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b12bd73499392693e8f4f534746e50a6c2846dcf))
* popup button issues (FM-342) ([#1459](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1459)) ([050f601](https://github.com/curiouslearning/FeedTheMonsterJS/commit/050f6010072931694d633245827c8283b43d41cb))
* Predevelop build with change in delay to switch screen ([c190bdd](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c190bddca5b40d6c1929371b20d7faa8443475db))
* prompt alignment in other language (Fm-463) ([#1639](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1639)) ([2cf9e23](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2cf9e235ff40ed69919ecd60d3ac40d73d4435f1))
* remove console log (FM-385) ([b98fb0f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b98fb0f38b55ed0be96adfc087fee3f36db0a9ac))
* remove console log in the callevolution function ([10e41e3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/10e41e3a9586961fec73ba1ca382603e36fc919f))
* remove console logs (FM-328) ([e9f7fb1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e9f7fb185ec0567bc664ddbf59ea2b64615227e7))
* remove highlight on play button from prompt when pressed (FM-463) ([#1635](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1635)) ([fc82ff4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/fc82ff40973b017db88b8f5f4a3731aa0fe742a5))
* remove the button css styling in css file (FM-355) ([#1527](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1527)) ([1d140d9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1d140d919040cd147969e46dfa69b78f811787a8))
* removed console log (FM-345) ([2d49b18](https://github.com/curiouslearning/FeedTheMonsterJS/commit/2d49b18ef76e7d5141f442aa837c9740f43be456))
* revert global variables (FM-328) ([42ff125](https://github.com/curiouslearning/FeedTheMonsterJS/commit/42ff12567e35d57d92bd70510b9d8c2d87b0fc30))
* Reverted back the original implementation for minY (FM-441) ([#1628](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1628)) ([6d4fc5e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6d4fc5e054e394688b1290144d2bd9b6dd496c48))
* service-worker update only (FM-330) ([#1424](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1424)) ([70b4766](https://github.com/curiouslearning/FeedTheMonsterJS/commit/70b476634561efac16848a7d2ba537b2776d646e))
* Stacking volume issue in pause button (FM-329) ([#1421](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1421)) ([7299d68](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7299d687fd806d6f221f83cbc37b1ff01d7ded04))
* stone and prompt overlap issue (Fm-463) ([#1637](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1637)) ([8afca45](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8afca45630323a32f41d9989c8e043d91dee9a2a))
* stone overlaps in egg monster (FM-365) ([#1519](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1519)) ([a37ec82](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a37ec821e83d2ebe71ff0c03e21504ee76d30510))
* stuck when repeatedly click on the buttons in pause popup ([#1444](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1444)) ([dd5226d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/dd5226deba7419402448be0262fbfcb156f7f86f))
* tamil build ([31bfe51](https://github.com/curiouslearning/FeedTheMonsterJS/commit/31bfe5115508ccb6dc353d33174d010673b1efea))
* tamil build ([3ee5423](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3ee54238e7f8c521c4c91a8f0ca7c4525240d94e))
* text in prompt bg (Fm-457) ([#1626](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1626)) ([8add18a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8add18a77f13b562f94197c291747d45b3f737fc))
* the issue with the pulse effect of prompt bg and highlight issue (FM-457) ([#1630](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1630)) ([d635894](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d63589439c6f1649754a9d136e0671c69b978eb6))
* The monster animation does not go to idle state once the puzzle is completed (FM-345) ([659325e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/659325eaeda6c5cdacfe0e38e9b7d01a33718afe))
* The monster animation does not go to idle state once the puzzle is completed (FM-345) ([05b9a67](https://github.com/curiouslearning/FeedTheMonsterJS/commit/05b9a67f4311a8ef18655c0a0d9513c9512b7d71))
* the prompt text highlighting when it has more than 1 or more characters in foilstones (FM-463) ([#1643](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1643)) ([9386487](https://github.com/curiouslearning/FeedTheMonsterJS/commit/938648731231f40d6d151717bf03e59cc7188114))
* update build files (FM-375) ([584e20f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/584e20f3191ca64e5cba3fdeee13ef46c79fb8de))
* update build folder (FM-353) ([#1482](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1482)) ([071b47f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/071b47f7f85b6275942cb90c0f6d3acfee4f2cc2))
* updated test cases (FM-341) ([19ccb68](https://github.com/curiouslearning/FeedTheMonsterJS/commit/19ccb68e7c6fbf92847fc508980b5a7aec8eeb40))
* using DAO for states (FM-328) ([eeb7bce](https://github.com/curiouslearning/FeedTheMonsterJS/commit/eeb7bce64ae45f8f2d73f0e77249d505572ca76e))
* version update ([#1458](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1458)) ([7dcd4b5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7dcd4b5576fcab3d4eb7d8c1565ef014c2fa4a1e))
* version-update ([45c137d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/45c137d416ecb3466cb3f1102733b6b03391985e))

* bangla ([0f1649f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0f1649f9abd7af977a4ce95fc12b4730f916b047))
* bangla build folder ([d451862](https://github.com/curiouslearning/FeedTheMonsterJS/commit/d451862a513f3f14507384272ae5f3c495be02f1))
* farsi build folder ([8d9c66f](https://github.com/curiouslearning/FeedTheMonsterJS/commit/8d9c66fc61f6f74393abf87303add425117ca7da))
* farsi rebuild ([b0df37a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b0df37ae7d98485db7c338f2a55518a229b29b39))
* farsi updated ([6e66a63](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6e66a63ce9028cb4484a79a8ae4a4b5cbc4a148d))
* Hotfix Disabled the Dev button on production ([#1671](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1671)) ([cb8a2cc](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cb8a2cc7d421ffeb73de12f955005e4563f11ff7)), closes [#1445](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1445) [#1435](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1435) [#1370](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1370) [#1374](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1374) [#1372](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1372)
* tamil build ([3ee5423](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3ee54238e7f8c521c4c91a8f0ca7c4525240d94e))
* version-update ([45c137d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/45c137d416ecb3466cb3f1102733b6b03391985e))

## [1.0.39](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.38...1.0.39) (2025-03-05)


### Features

* new build workflow ([83d0ab9](https://github.com/curiouslearning/FeedTheMonsterJS/commit/83d0ab993592d58ae8a1709c0ea4ef392406e2ae))

### Bug Fixes

* added workspaces for ci ([b5e67df](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b5e67df4f97e2510a5aa9e1980fe694166470568))
* alignment issue ([09a5771](https://github.com/curiouslearning/FeedTheMonsterJS/commit/09a5771188b1b9d9010f2fda85a98ab7f75bece9))
* bangla matchfirst ([f38768e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f38768e426e05b019484faa7ab04bdb99298caec))
* build race condition ([bdcc17e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/bdcc17eb53508c5854f7be13885a32d73d16f425))
* build script and workbox injection ([c9d6aa3](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c9d6aa37792dfb06818be2daf8a977b97f163897))
* changes for matchfirst level  ([]) brackets ([701a984](https://github.com/curiouslearning/FeedTheMonsterJS/commit/701a9844e14cd2bf2427dd7370fbf0a92ff94001))
* cicd, disable builds on circle ci, build needs to be triggered on commit/pr ([294b355](https://github.com/curiouslearning/FeedTheMonsterJS/commit/294b355d0c063288dc37de8a7b55072c55f61e8c))
* Cr-246 Kannada language build ([#1532](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1532)) ([0832ac1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0832ac1f247eef6093bf219fc995028b47175c41))
* CR-249 arabic test build ([c51776a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c51776a015634d76b10f055f6b07c6beb217c7d4))
* CR-257 stone text ([b4ceafa](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b4ceafa0365fd4c24c3d0e4a1eb035b99ed849ca))
* dev local env ([e4571d5](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e4571d54c3998e8a04f6f33a0eb5546adcc20f95))
* disabled watch on production mode ([20940e1](https://github.com/curiouslearning/FeedTheMonsterJS/commit/20940e116b9075b92155571f3417186496ee2820))
* farsi json build ([3cb9453](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3cb9453da5fd490987fa7f3864cced53d053a220))
* kannada feedback audios ([a93e3be](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a93e3bed049e3c16702f49095e3d1b2c1af1b75d))
* removed build, added ignores and webpack updates ([b08538a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b08538a3c9f8fa6a51dcceeb61e14861cf5f7598))
* renamed dev to build ([6acc24c](https://github.com/curiouslearning/FeedTheMonsterJS/commit/6acc24c594efb08d49cd99ab684eb95db8f92634))
* reverted changes ([e878c2a](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e878c2a804e8cdbe30e4b39bd37559d66c5bfb2d))
* schema fix ([037f065](https://github.com/curiouslearning/FeedTheMonsterJS/commit/037f0651910befe84752a9a54206049193e54798))
* Telugu build ([1eecc1d](https://github.com/curiouslearning/FeedTheMonsterJS/commit/1eecc1dd34d223b4533866c65987bdd185975497))

## [1.0.38](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.37...1.0.38) (2024-12-20)


### Features

* Update caboverdecreole.json (CR-159)([9f79685](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9f7968584b93233f9cf4a6e58c97b777f290bb09))


## [1.0.37](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.36...1.0.37) (2024-12-09)


### Features

* Enhance feedback animation (FM-69) ([bd4c5f8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/bd4c5f8f49f1e2b391f52008d9d1a21b6279dc61))
* FM-243 - reusable helpers and applied adjustments Build Folder deployment ([19cecad](https://github.com/curiouslearning/FeedTheMonsterJS/commit/19cecadc3ccc31129fc14f16e97b6dd5684e8fe6))
* FM-245 - remove unused imports/code ([f6d6f00](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f6d6f009e02b3e43dc16ad6faf0a84d558186a0d))
* FM-245 - remove unused imports/code ([04ac190](https://github.com/curiouslearning/FeedTheMonsterJS/commit/04ac1900eb3f7e028f9108f49b42df4d30672f0a))
* Update build files ([48ee4a0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/48ee4a0cd915029a9b5bc3c237292c2d10ee972a))
* Update build files ([#1350](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1350)) ([db0ebe8](https://github.com/curiouslearning/FeedTheMonsterJS/commit/db0ebe836f472fa759bdb553a6142eff0b6b0559))
* Update build folder ([a5c740b](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a5c740b24ce179c993d4a0bb702a05f46cde012e))
* Update build folder ([#1339](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1339)) ([208b4f2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/208b4f29fce8c1e63bcdc6d4b89ec23fd80864cc)), closes [#1325](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1325) [#1335](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1335)

### Bug Fixes
* assetlinks.json ([7123282](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7123282f8f0a816226f5126e78f8bf82665143f5))
* Bangla  json fix ([be47ea6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/be47ea6e8fd088d9101489a0bd4eb618c9fde741))
* Oromo build ([cbb28d2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cbb28d2a54fa0e7b2429eda07438a3383332dbad))
* release notes testing ([32dd129](https://github.com/curiouslearning/FeedTheMonsterJS/commit/32dd1293e173303011cee8e41726eab8893e8d61))

## [1.0.36](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.35...1.0.36) (2024-11-13)

### Features

* Enhance feedback animation (FM-69) ([c130913](https://github.com/curiouslearning/FeedTheMonsterJS/commit/c130913afd93805683b69878b7e46dfbb0b69625))
* Ensure feedback text effect fits properly in all devices (FM-278) ([#1354](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1354)) ([ab9cd74](https://github.com/curiouslearning/FeedTheMonsterJS/commit/ab9cd74c4547df9c3e1bdd7d0e701a33f2cb8a23))
* Ensures ensures that load Title and Feedback Custom Font loads before anything (FM-278) ([#1357](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1357)) ([f47c849](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f47c8491ebe9b80ca0f5ff5281808a9c1dc0f1b1))
* Fix level selection scene (FM-69) ([702e266](https://github.com/curiouslearning/FeedTheMonsterJS/commit/702e26633501c1b20ea80b26713c28e7231b832d))
* FM-243 - reusable helpers and applied adjustments ([cddc878](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cddc878addfd7ec5b0a7a835474ba4dfa01795db))
* FM-245 - remove unused imports/code ([bb9bbff](https://github.com/curiouslearning/FeedTheMonsterJS/commit/bb9bbff0ddf04bcb52d5009b483e2e733cc3ade7))
* Only appear on next playable level (FM-271) ([#1360](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1360)) ([0575114](https://github.com/curiouslearning/FeedTheMonsterJS/commit/0575114498420446fe75e07c9db801fcab798f08))
* Revamp feed the monster design (FM-272) ([#1343](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1343)) ([24d9ea4](https://github.com/curiouslearning/FeedTheMonsterJS/commit/24d9ea4fd75b551fb80bfa07fdec94fd91e99598))
* Subtle attention drawing animation on level icons (FM-271) ([#1353](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1353)) ([b70416e](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b70416e7cbfbc39be83600576976aed66a9291a2))

### Bug Fixes
* Amharic rebuild ([4b7a825](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4b7a82586ff5a098e7e468c21bec43ed8532c246))
* Audio issue when dragging (FM-313) ([#1387](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1387)) ([941bcb0](https://github.com/curiouslearning/FeedTheMonsterJS/commit/941bcb03dc8fbd493242ed754f79134fc9a05c33))
* Bangla json ([#1415](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1415)) ([46e4d38](https://github.com/curiouslearning/FeedTheMonsterJS/commit/46e4d38166f401bf6aa8dde061f416c81e776054))
* Build Folder Deployment ([f158502](https://github.com/curiouslearning/FeedTheMonsterJS/commit/f1585027466bb0d495bdcacfe2a3dc97fe378a88))
* Build folder for trail effect updated ([3713780](https://github.com/curiouslearning/FeedTheMonsterJS/commit/3713780827fe725f600916ff4e313d39712f1533))
* Button click audio plays even if there is no button element present on the screen. (FM-309) ([#1363](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1363)) ([9954af6](https://github.com/curiouslearning/FeedTheMonsterJS/commit/9954af62413aa02536071bb1470ac8a231d55b39))
* Fix the screen get stuck if navigating last page in level selection screen ([#1362](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1362)) ([86342da](https://github.com/curiouslearning/FeedTheMonsterJS/commit/86342da6aa0c7acb95e3e8c0343a93de8ad3805c))
* Oromo build ([cbb28d2](https://github.com/curiouslearning/FeedTheMonsterJS/commit/cbb28d2a54fa0e7b2429eda07438a3383332dbad))
* Remove Next Level Icon after completing the Last Level of FTM (FM-281) ([#1355](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1355)) ([a5e1506](https://github.com/curiouslearning/FeedTheMonsterJS/commit/a5e1506fd49ab0a2463cbf13641a75bb44da360c))
* Screen stuck if dragging or touching in the screen when stone is not yet present in the canvas (FM-313) ([#1373](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1373)) ([b91fbed](https://github.com/curiouslearning/FeedTheMonsterJS/commit/b91fbedb56a07b3c5d54fe2dfce5b66ae6d104bf))
* Screen stuck when dragging and no stone (FM-313) ([#1380](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1380)) ([890e1ee](https://github.com/curiouslearning/FeedTheMonsterJS/commit/890e1ee53e576c85bc43993cb495bdee59ffa085))
* Tigragna build ([#1379](https://github.com/curiouslearning/FeedTheMonsterJS/issues/1379)) ([7240770](https://github.com/curiouslearning/FeedTheMonsterJS/commit/72407700a063650e1a5534be3ee68f0260defb55))

## [1.0.35](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.31...1.0.34) (2024-10-11)

### Features
* Button Click Effect: Added a click effect for all buttons across the application, including level buttons.
* Sparkle Effect: Introduced a sparkle effect when dragging stones or when the user moves their finger on the gameplay screen.
* New Title Design: Updated the "Feed the Monster" title on the start screen to better align with the gameplay theme.
* Multi-Letter Selection: Added a new feature allowing users to select multiple stones at once in word levels and feed them to the Monster.
* Level Button Pulse Effect: Added a pulse effect for level buttons to indicate the user’s current level.
* New Feedback Design: Introduced a redesigned feedback text with animation, supporting all available languages.
### Bug Fixes
* Progress Bar Loading Issue: Fixed an issue where the progress bar was not loading correctly on the initial screen while content was downloading.
* Last Level Button Bug: Removed the "Next Level" button from the final level of the game.
* Monster Mouth Bug: Resolved the issue where the Monster’s mouth stayed open after selecting and releasing a stone without input.
* Stuck on Last Level: Fixed a bug where the screen would freeze when navigating to the last level screen and trying to return.
* Button Audio Issue: Fixed an issue where the button click sound would play even when the UI was not visible.

## [1.0.34](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.31...1.0.34) (2024-08-28)


### Bug Fixes

* Fm-201( Updated Bangla Audios!) ([7115cad](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7115cadf07ca77bdb2d6adecbfae55b5b5e8dcbd))
* fm-201(Updated Bangla Audios with the right Audios!) ([e808644](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e80864430786d571867d29fed36148c5675db648))
* Resolved Kirundi feedback mismatching issue! ([4dc5bef](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4dc5beff4c4190087b637b5ffedffe72387b9bac))

## [1.0.32](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.31...1.0.32) (2024-07-10)


### Bug Fixes

* Fm-201( Updated Bangla Audios!) ([7115cad](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7115cadf07ca77bdb2d6adecbfae55b5b5e8dcbd))
* fm-201(Updated Bangla Audios with the right Audios!) ([e808644](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e80864430786d571867d29fed36148c5675db648))
* Resolved Kirundi feedback mismatching issue! ([4dc5bef](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4dc5beff4c4190087b637b5ffedffe72387b9bac))

## [1.0.31](https://github.com/curiouslearning/FeedTheMonsterJS/compare/1.0.31...1.0.31) (2024-07-10)


### Bug Fixes

* Fm-201( Updated Bangla Audios!) ([7115cad](https://github.com/curiouslearning/FeedTheMonsterJS/commit/7115cadf07ca77bdb2d6adecbfae55b5b5e8dcbd))
* fm-201(Updated Bangla Audios with the right Audios!) ([e808644](https://github.com/curiouslearning/FeedTheMonsterJS/commit/e80864430786d571867d29fed36148c5675db648))
* Resolved Kirundi feedback mismatching issue! ([4dc5bef](https://github.com/curiouslearning/FeedTheMonsterJS/commit/4dc5beff4c4190087b637b5ffedffe72387b9bac))
