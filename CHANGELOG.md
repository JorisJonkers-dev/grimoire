# Changelog

## [1.7.1](https://github.com/JorisJonkers-dev/grimoire/compare/v1.7.0...v1.7.1) (2026-12-31)


### Bug Fixes

* **ci:** cancel superseded runs and skip label events ([#475](https://github.com/JorisJonkers-dev/grimoire/issues/475)) ([f2405d3](https://github.com/JorisJonkers-dev/grimoire/commit/f2405d3da86ac293d18d4397dd56bcc8255edd8f))
* **deps:** update minor and patch dependencies ([#473](https://github.com/JorisJonkers-dev/grimoire/issues/473)) ([e69f106](https://github.com/JorisJonkers-dev/grimoire/commit/e69f10665fee71773658f2796b864e35184476c3))
* **deps:** update minor and patch dependencies ([#494](https://github.com/JorisJonkers-dev/grimoire/issues/494)) ([c609ab7](https://github.com/JorisJonkers-dev/grimoire/commit/c609ab79b949c4de505cf2b455b220df45495a3a))
* **deps:** update minor and patch dependencies ([#509](https://github.com/JorisJonkers-dev/grimoire/issues/509)) ([f5a980f](https://github.com/JorisJonkers-dev/grimoire/commit/f5a980f5681a67f2a617e500c6f9d7583d096e01))
* **deps:** update module golang.org/x/crypto to v0.59.0 [security] ([#489](https://github.com/JorisJonkers-dev/grimoire/issues/489)) ([02dcac9](https://github.com/JorisJonkers-dev/grimoire/commit/02dcac91fdced644a56caf55df2efe3585e07e67))

## [1.7.0](https://github.com/JorisJonkers-dev/grimoire/compare/v1.6.0...v1.7.0) (2026-11-12)


### Features

* fake OIDC provider ([#399](https://github.com/JorisJonkers-dev/grimoire/issues/399)) ([#456](https://github.com/JorisJonkers-dev/grimoire/issues/456)) ([57f7786](https://github.com/JorisJonkers-dev/grimoire/commit/57f7786780e63798236b408446e68c8c877a25d9))


### Bug Fixes

* **ci:** unpin squawk and check only new migrations for ban-drop-constraint ([#470](https://github.com/JorisJonkers-dev/grimoire/issues/470)) ([f3d525f](https://github.com/JorisJonkers-dev/grimoire/commit/f3d525f20efad7c7162545d2ee32edd2f282be88))
* **deps:** update minor and patch dependencies ([#233](https://github.com/JorisJonkers-dev/grimoire/issues/233)) ([a2cfbdd](https://github.com/JorisJonkers-dev/grimoire/commit/a2cfbdddcfebd575392d2ade496595cddee619a7))
* **hygiene:** never cancel a run of the required hygiene checks ([#472](https://github.com/JorisJonkers-dev/grimoire/issues/472)) ([7d48147](https://github.com/JorisJonkers-dev/grimoire/commit/7d481475bbf330da45fa2f7e3cb95ce1b6073168))
* **web:** make control names carry their visible text on every page ([#471](https://github.com/JorisJonkers-dev/grimoire/issues/471)) ([9335fc9](https://github.com/JorisJonkers-dev/grimoire/commit/9335fc9cb610befc74024481ef27558097f4dc68))

## [1.6.0](https://github.com/JorisJonkers-dev/grimoire/compare/v1.5.0...v1.6.0) (2026-11-10)


### Features

* **web:** demo mode on typed in-browser mocks with a role switcher ([#446](https://github.com/JorisJonkers-dev/grimoire/issues/446)) ([25a464c](https://github.com/JorisJonkers-dev/grimoire/commit/25a464c3e243d66cd0461b902ba54daf30c1e273))

## [1.5.0](https://github.com/JorisJonkers-dev/grimoire/compare/v1.4.0...v1.5.0) (2026-10-21)


### Features

* the images lock records the image's software version, through the shared lock step ([#381](https://github.com/JorisJonkers-dev/grimoire/issues/381)) ([59a3923](https://github.com/JorisJonkers-dev/grimoire/commit/59a392363ef8ea554653ccce968c50115ea82d0e))


### Bug Fixes

* CI installs vacuum as a release binary, not a build from source ([#376](https://github.com/JorisJonkers-dev/grimoire/issues/376)) ([e0a0df7](https://github.com/JorisJonkers-dev/grimoire/commit/e0a0df768e8011c029fc703dea6a532d3dc8a2b1))

## [1.4.0](https://github.com/JorisJonkers-dev/grimoire/compare/v1.3.0...v1.4.0) (2026-10-16)


### Features

* **api:** activate an Effect on the targets its Targeting allows in a live Session ([#366](https://github.com/JorisJonkers-dev/grimoire/issues/366)) ([6a8fc7b](https://github.com/JorisJonkers-dev/grimoire/commit/6a8fc7b3fd622128384ba1d016122aec1ccd1204))
* **api:** an Activation's initial save decides which targets the Effect lands on ([#367](https://github.com/JorisJonkers-dev/grimoire/issues/367)) ([1dfd135](https://github.com/JorisJonkers-dev/grimoire/commit/1dfd135055f8bec3c1901b75f3a7f387df325fcf))
* **api:** read the SRD Design files and load their Effects at start ([#362](https://github.com/JorisJonkers-dev/grimoire/issues/362)) ([7620060](https://github.com/JorisJonkers-dev/grimoire/commit/76200606f70c91d14443ee6f61430e1c2142aba6))
* **api:** Targeting states what an Activation may pick, and refuses each illegal pick ([#364](https://github.com/JorisJonkers-dev/grimoire/issues/364)) ([97a468e](https://github.com/JorisJonkers-dev/grimoire/commit/97a468e63157d09253d8a9c3feed98f7309dbfae))
* author Scaling in the builders, on each Part and on the spell ([#361](https://github.com/JorisJonkers-dev/grimoire/issues/361)) ([23cb8a2](https://github.com/JorisJonkers-dev/grimoire/commit/23cb8a2e72a6a628c048adcf646d08535a873b42))
* **compendium:** read usage limits, legendary cost and casting options; apply correction files ([#347](https://github.com/JorisJonkers-dev/grimoire/issues/347)) ([49c644c](https://github.com/JorisJonkers-dev/grimoire/commit/49c644c8c5e922dabcad9ca33f89f7464aa8edb4))
* publish an Intent Fragment as the Project grimoire ([#369](https://github.com/JorisJonkers-dev/grimoire/issues/369)) ([92f8e4c](https://github.com/JorisJonkers-dev/grimoire/commit/92f8e4c5818e1dc4a9a589658ccb07f617604910))


### Bug Fixes

* **ci:** make the mutation gate fail when a mutant lives ([#363](https://github.com/JorisJonkers-dev/grimoire/issues/363)) ([cff703b](https://github.com/JorisJonkers-dev/grimoire/commit/cff703ba5d0df7fa7d0bf3a5de0bb0359c1f97e8))

## [1.3.0](https://github.com/JorisJonkers-dev/grimoire/compare/v1.2.1...v1.3.0) (2026-10-06)


### Features

* a Character's own page and Level-up in the Soft design language ([#227](https://github.com/JorisJonkers-dev/grimoire/issues/227)) ([20c0506](https://github.com/JorisJonkers-dev/grimoire/commit/20c050665353dae94ba0fd2bb3159f238cfb4ef4))
* a Proposal in the Soft design language ([#228](https://github.com/JorisJonkers-dev/grimoire/issues/228)) ([eb07243](https://github.com/JorisJonkers-dev/grimoire/commit/eb07243c5efc63365ea369a3ef740d5d6b644804))
* Account, Admin, Friends and Conversations in the Soft design language ([#222](https://github.com/JorisJonkers-dev/grimoire/issues/222)) ([a977b9e](https://github.com/JorisJonkers-dev/grimoire/commit/a977b9ef9ce0f0ec380984e9ade83eb89b036ec3))
* Admin account page, Access Tokens and Notifications in the Soft design language ([#226](https://github.com/JorisJonkers-dev/grimoire/issues/226)) ([b1887fc](https://github.com/JorisJonkers-dev/grimoire/commit/b1887fc2f5295e7b3231d5eb25b67224247e2eac))
* Character sheet, Search and Campaign pages in the Soft design language ([#223](https://github.com/JorisJonkers-dev/grimoire/issues/223)) ([7857e10](https://github.com/JorisJonkers-dev/grimoire/commit/7857e10ec6459535c6aa8941bf574ee5fc249870))
* Dashboard, Compendium and page heads in the Soft design language ([#220](https://github.com/JorisJonkers-dev/grimoire/issues/220)) ([81f945d](https://github.com/JorisJonkers-dev/grimoire/commit/81f945df658289ef077647917de3fd5f63aabea1))
* Grimoire v2: difficulty presets, karmic dice and showing DCs ([#213](https://github.com/JorisJonkers-dev/grimoire/issues/213)) ([4e5e21c](https://github.com/JorisJonkers-dev/grimoire/commit/4e5e21c327cb2f3b92a4608b8e8443c4b8da6261)), closes [#172](https://github.com/JorisJonkers-dev/grimoire/issues/172)
* Grimoire v2: keyboard shortcuts and gamepad navigation ([#218](https://github.com/JorisJonkers-dev/grimoire/issues/218)) ([12940c1](https://github.com/JorisJonkers-dev/grimoire/commit/12940c1a5fa23d6d842776d111b357040996ff87)), closes [#173](https://github.com/JorisJonkers-dev/grimoire/issues/173)
* invite, emailed link and external login pages in the sign-in frame ([#225](https://github.com/JorisJonkers-dev/grimoire/issues/225)) ([2513bfe](https://github.com/JorisJonkers-dev/grimoire/commit/2513bfe31b7e957f95e6482cdf1e99b3a16ddc59))
* Library entry, builders and the Character builder in the Soft design language ([#224](https://github.com/JorisJonkers-dev/grimoire/issues/224)) ([50b38d8](https://github.com/JorisJonkers-dev/grimoire/commit/50b38d8f85e1fd596915d7d1e133339913510e38))
* live play over the map, in the Soft design language ([#221](https://github.com/JorisJonkers-dev/grimoire/issues/221)) ([e90d785](https://github.com/JorisJonkers-dev/grimoire/commit/e90d785496def4b9801ba48ca41a13dfd66316de))
* the Soft component system and the app shell from the design canvas ([#219](https://github.com/JorisJonkers-dev/grimoire/issues/219)) ([02868be](https://github.com/JorisJonkers-dev/grimoire/commit/02868be281649ae1f17b1a36469913fd6c7c9dcb))


### Bug Fixes

* **deps:** update minor and patch dependencies ([#231](https://github.com/JorisJonkers-dev/grimoire/issues/231)) ([2ea0549](https://github.com/JorisJonkers-dev/grimoire/commit/2ea0549a434b0e49cfa01c592a46a7fc3b2653d1))

## [1.2.1](https://github.com/JorisJonkers-dev/grimoire/compare/v1.2.0...v1.2.1) (2026-10-04)


### Bug Fixes

* sign-in page centred, with both the external login and the Username ([#214](https://github.com/JorisJonkers-dev/grimoire/issues/214)) ([6282976](https://github.com/JorisJonkers-dev/grimoire/commit/6282976c29f396d002caee3c5829d2dfafcc6cab))

## [1.2.0](https://github.com/JorisJonkers-dev/grimoire/compare/v1.1.0...v1.2.0) (2026-10-04)


### Features

* Grimoire v2 campaign: Factions, Standing and the archetype catalogue ([#198](https://github.com/JorisJonkers-dev/grimoire/issues/198)) ([6ec0dcf](https://github.com/JorisJonkers-dev/grimoire/commit/6ec0dcf0828ab45ed02a923c3082c92fb6cfb12f)), closes [#157](https://github.com/JorisJonkers-dev/grimoire/issues/157)
* Grimoire v2 campaign: Quests and Lore in the Journal ([#201](https://github.com/JorisJonkers-dev/grimoire/issues/201)) ([35b1900](https://github.com/JorisJonkers-dev/grimoire/commit/35b1900bc3591c862baa77fda742b126d004425a)), closes [#160](https://github.com/JorisJonkers-dev/grimoire/issues/160)
* Grimoire v2 campaign: Rule Variants as Campaign switches ([#202](https://github.com/JorisJonkers-dev/grimoire/issues/202)) ([9ff794c](https://github.com/JorisJonkers-dev/grimoire/commit/9ff794c6793648318d0ce3e2d5a5a41157ca2fb8)), closes [#161](https://github.com/JorisJonkers-dev/grimoire/issues/161)
* Grimoire v2 campaign: Standing shapes social checks, prices, first reactions and encounters ([#199](https://github.com/JorisJonkers-dev/grimoire/issues/199)) ([c93ec8a](https://github.com/JorisJonkers-dev/grimoire/commit/c93ec8a1033d92ce160fff9832768e3d34a1190c)), closes [#158](https://github.com/JorisJonkers-dev/grimoire/issues/158)
* Grimoire v2 campaign: Tracks with thresholds ([#204](https://github.com/JorisJonkers-dev/grimoire/issues/204)) ([adc7f55](https://github.com/JorisJonkers-dev/grimoire/commit/adc7f5531c3198aa1df2ab1bf71b0903b6041f30)), closes [#163](https://github.com/JorisJonkers-dev/grimoire/issues/163)
* Grimoire v2 dice: Dice Sets, pictures on the unwrapped faces, sharing and copies ([#190](https://github.com/JorisJonkers-dev/grimoire/issues/190)) ([b0ef462](https://github.com/JorisJonkers-dev/grimoire/commit/b0ef462c1ff9418cea8f7289582936c425f460a7)), closes [#148](https://github.com/JorisJonkers-dev/grimoire/issues/148)
* Grimoire v2 dice: GPU dice on the server's result and the typed Roll Card ([#189](https://github.com/JorisJonkers-dev/grimoire/issues/189)) ([7c4f410](https://github.com/JorisJonkers-dev/grimoire/commit/7c4f410ea7805cd670422761ad60fd4414685cf2)), closes [#147](https://github.com/JorisJonkers-dev/grimoire/issues/147) [#149](https://github.com/JorisJonkers-dev/grimoire/issues/149)
* Grimoire v2 homebrew builders: spells, items, subclasses, classes, species, backgrounds, feats, conditions and monsters ([#184](https://github.com/JorisJonkers-dev/grimoire/issues/184)) ([643ec5a](https://github.com/JorisJonkers-dev/grimoire/commit/643ec5a8cdd2302bf82da3397dd8b1d22b607c31)), closes [#131](https://github.com/JorisJonkers-dev/grimoire/issues/131) [#132](https://github.com/JorisJonkers-dev/grimoire/issues/132) [#133](https://github.com/JorisJonkers-dev/grimoire/issues/133) [#134](https://github.com/JorisJonkers-dev/grimoire/issues/134) [#135](https://github.com/JorisJonkers-dev/grimoire/issues/135) [#136](https://github.com/JorisJonkers-dev/grimoire/issues/136) [#137](https://github.com/JorisJonkers-dev/grimoire/issues/137) [#138](https://github.com/JorisJonkers-dev/grimoire/issues/138)
* Grimoire v2 Inventory: slots, attunement, weapon sets, loot claims and trading ([#181](https://github.com/JorisJonkers-dev/grimoire/issues/181)) ([3d9092e](https://github.com/JorisJonkers-dev/grimoire/commit/3d9092eed358dabdd83d424c7a404ccf401bec8e))
* Grimoire v2 Library: entries, Collections, Proposals, Shared Library and JSON transfer ([#183](https://github.com/JorisJonkers-dev/grimoire/issues/183)) ([751e666](https://github.com/JorisJonkers-dev/grimoire/commit/751e666b7bc76eee3602d40ce95ece21b8fd37c9))
* Grimoire v2 library: Roll Tables and Rule Variants a DM authors from hook points ([#203](https://github.com/JorisJonkers-dev/grimoire/issues/203)) ([734106e](https://github.com/JorisJonkers-dev/grimoire/commit/734106e2d5dfe379563e3e5354f6db5cc46ee105)), closes [#162](https://github.com/JorisJonkers-dev/grimoire/issues/162)
* Grimoire v2 live play: a split party plays as groups on maps of their own ([#192](https://github.com/JorisJonkers-dev/grimoire/issues/192)) ([28a1130](https://github.com/JorisJonkers-dev/grimoire/commit/28a1130b16ab4058fd203db77278883f7da7c43d)), closes [#151](https://github.com/JorisJonkers-dev/grimoire/issues/151)
* Grimoire v2 live play: action bars, phone play and the DM console ([#187](https://github.com/JorisJonkers-dev/grimoire/issues/187)) ([a4622ad](https://github.com/JorisJonkers-dev/grimoire/commit/a4622ad1744ebf12abc0b61d045f5e5decf5bb34)), closes [#142](https://github.com/JorisJonkers-dev/grimoire/issues/142) [#143](https://github.com/JorisJonkers-dev/grimoire/issues/143) [#144](https://github.com/JorisJonkers-dev/grimoire/issues/144)
* Grimoire v2 live play: Checkpoints, rewind and a Campaign played without undo ([#191](https://github.com/JorisJonkers-dev/grimoire/issues/191)) ([b415262](https://github.com/JorisJonkers-dev/grimoire/commit/b415262725fd5f772db0f5c47165595184efe457)), closes [#150](https://github.com/JorisJonkers-dev/grimoire/issues/150)
* Grimoire v2 live play: Companions and hirelings travel with the party ([#193](https://github.com/JorisJonkers-dev/grimoire/issues/193)) ([043a646](https://github.com/JorisJonkers-dev/grimoire/commit/043a64672e0eb25a39e45ad56058b2c86a6f2917)), closes [#152](https://github.com/JorisJonkers-dev/grimoire/issues/152)
* Grimoire v2 live play: shared roster strip, initiative reveal, turn banner and confirmed moves ([#185](https://github.com/JorisJonkers-dev/grimoire/issues/185)) ([6407c84](https://github.com/JorisJonkers-dev/grimoire/commit/6407c849f6e4b078659f620e5493ea56c67dbc98)), closes [#139](https://github.com/JorisJonkers-dev/grimoire/issues/139) [#140](https://github.com/JorisJonkers-dev/grimoire/issues/140) [#141](https://github.com/JorisJonkers-dev/grimoire/issues/141)
* Grimoire v2 live play: the DM's phone remote and the Table Display ([#188](https://github.com/JorisJonkers-dev/grimoire/issues/188)) ([d2094c4](https://github.com/JorisJonkers-dev/grimoire/commit/d2094c473fe66e60ffe9069af70eaf2304dcb243)), closes [#145](https://github.com/JorisJonkers-dev/grimoire/issues/145) [#146](https://github.com/JorisJonkers-dev/grimoire/issues/146)
* Grimoire v2 maps: fog on the world map follows Found Maps ([#196](https://github.com/JorisJonkers-dev/grimoire/issues/196)) ([7d377ef](https://github.com/JorisJonkers-dev/grimoire/commit/7d377ef735cb9749e0ee6dd62fe70a23a4915110)), closes [#155](https://github.com/JorisJonkers-dev/grimoire/issues/155)
* Grimoire v2 maps: per-Map scale and calibrated grids on picture maps ([#194](https://github.com/JorisJonkers-dev/grimoire/issues/194)) ([6f6598a](https://github.com/JorisJonkers-dev/grimoire/commit/6f6598a186901778ea64a34df957ef0b2fc6fcb5)), closes [#153](https://github.com/JorisJonkers-dev/grimoire/issues/153)
* Grimoire v2 maps: route measuring and travel estimates ([#195](https://github.com/JorisJonkers-dev/grimoire/issues/195)) ([8eaec40](https://github.com/JorisJonkers-dev/grimoire/commit/8eaec40e9f499c3fe2e835fc73442136e677e4dd)), closes [#154](https://github.com/JorisJonkers-dev/grimoire/issues/154)
* Grimoire v2 play: creatures carry an attitude towards each Character, and Influence moves it ([#200](https://github.com/JorisJonkers-dev/grimoire/issues/200)) ([eea2ebc](https://github.com/JorisJonkers-dev/grimoire/commit/eea2ebc4024e0f2981a6f36ccf1be0fcdf2d55cf)), closes [#159](https://github.com/JorisJonkers-dev/grimoire/issues/159)
* Grimoire v2 play: downtime days, crafting and Recipes ([#206](https://github.com/JorisJonkers-dev/grimoire/issues/206)) ([ec78b0d](https://github.com/JorisJonkers-dev/grimoire/commit/ec78b0dc0cd0d2450265b7f98c72d2c0d568a191)), closes [#165](https://github.com/JorisJonkers-dev/grimoire/issues/165)
* Grimoire v2 play: lingering injuries last until their cure ([#205](https://github.com/JorisJonkers-dev/grimoire/issues/205)) ([3de587c](https://github.com/JorisJonkers-dev/grimoire/commit/3de587c3524d1332b014b95fba7cfbd26d990846)), closes [#164](https://github.com/JorisJonkers-dev/grimoire/issues/164)
* Grimoire v2 play: mounts, riders and falling off ([#207](https://github.com/JorisJonkers-dev/grimoire/issues/207)) ([b1846eb](https://github.com/JorisJonkers-dev/grimoire/commit/b1846eb294674615632e7379e3275ff478392dae)), closes [#166](https://github.com/JorisJonkers-dev/grimoire/issues/166)
* Grimoire v2 play: the Game Clock keeps the time of day, and the party a Marching Order ([#197](https://github.com/JorisJonkers-dev/grimoire/issues/197)) ([e122c2c](https://github.com/JorisJonkers-dev/grimoire/commit/e122c2cc4d7e930204b4c8669bba93357359964b)), closes [#156](https://github.com/JorisJonkers-dev/grimoire/issues/156)
* Grimoire v2 play: vehicles and ships ([#208](https://github.com/JorisJonkers-dev/grimoire/issues/208)) ([499516c](https://github.com/JorisJonkers-dev/grimoire/commit/499516ccb74035cf930c7a17d6de3f4906f43db0)), closes [#167](https://github.com/JorisJonkers-dev/grimoire/issues/167)
* Grimoire v2: accessibility settings ([#212](https://github.com/JorisJonkers-dev/grimoire/issues/212)) ([cada0ae](https://github.com/JorisJonkers-dev/grimoire/commit/cada0aec4926737bbf1165926bbbd1af1b463c26)), closes [#171](https://github.com/JorisJonkers-dev/grimoire/issues/171)
* Grimoire v2: Dashboard and universal search with previews ([#209](https://github.com/JorisJonkers-dev/grimoire/issues/209)) ([578baa5](https://github.com/JorisJonkers-dev/grimoire/commit/578baa5a42c420dd0184ddda6d49549f2b63ee3f)), closes [#168](https://github.com/JorisJonkers-dev/grimoire/issues/168)
* Grimoire v2: MCP tools for Library, Homebrew, maps and Standing Changes ([#211](https://github.com/JorisJonkers-dev/grimoire/issues/211)) ([f2f6ee3](https://github.com/JorisJonkers-dev/grimoire/commit/f2f6ee3ec457812a37d7fc4d3cda8bff1daf10ff)), closes [#170](https://github.com/JorisJonkers-dev/grimoire/issues/170)
* Grimoire v2: Public Compendium with guides ([#210](https://github.com/JorisJonkers-dev/grimoire/issues/210)) ([c707645](https://github.com/JorisJonkers-dev/grimoire/commit/c707645c59173a44f2083e64ee751765d6a8e40c)), closes [#169](https://github.com/JorisJonkers-dev/grimoire/issues/169)

## [1.1.0](https://github.com/JorisJonkers-dev/grimoire/compare/v1.0.0...v1.1.0) (2026-10-02)


### Features

* Grimoire v2 Accounts and social: sign-in, two-step, Access Tokens, Friends, Notifications and Release Notes ([#179](https://github.com/JorisJonkers-dev/grimoire/issues/179)) ([829b40b](https://github.com/JorisJonkers-dev/grimoire/commit/829b40b07c3fd130f507cb2088bbd484590daa1a))
* Grimoire v2 Characters: creation wizard, sheet, level-up, spells, Heroic Inspiration and retraining ([#180](https://github.com/JorisJonkers-dev/grimoire/issues/180)) ([a15cdfa](https://github.com/JorisJonkers-dev/grimoire/commit/a15cdfad4fa521bbe6535905be3ffff0d02da8eb))
* Grimoire v2 foundations: data-driven Effects, Item Instances and the Soft component system ([#176](https://github.com/JorisJonkers-dev/grimoire/issues/176)) ([4c5d99a](https://github.com/JorisJonkers-dev/grimoire/commit/4c5d99a78452841f6c655356f87a96b995fb13e7))
* Grimoire v2 rules in play: mechanics as data, rests, 2024 actions, effects and the map ([#178](https://github.com/JorisJonkers-dev/grimoire/issues/178)) ([e1b4d27](https://github.com/JorisJonkers-dev/grimoire/commit/e1b4d27f5fa0c6c6a8d8fb9f05dff1e8d824e784))


### Bug Fixes

* **deps:** pin dependencies ([#45](https://github.com/JorisJonkers-dev/grimoire/issues/45)) ([5ee74bb](https://github.com/JorisJonkers-dev/grimoire/commit/5ee74bbac69fae2f853a0a285caeb8e82280f007))
* **deps:** update minor and patch dependencies ([#175](https://github.com/JorisJonkers-dev/grimoire/issues/175)) ([404d5be](https://github.com/JorisJonkers-dev/grimoire/commit/404d5be1c426a0bb28bde3a1bd10c4daa76d34ff))

## 1.0.0 (2026-10-01)


### Features

* **apps:** installable PWA, Web Push and the Capacitor Android shell ([#70](https://github.com/JorisJonkers-dev/grimoire/issues/70)) ([20078da](https://github.com/JorisJonkers-dev/grimoire/commit/20078dabed27e19445d9cbdaa63d19f4b776b99f))
* **campaign:** campaigns, members, invite links and roles ([#41](https://github.com/JorisJonkers-dev/grimoire/issues/41)) ([b738ec8](https://github.com/JorisJonkers-dev/grimoire/commit/b738ec85c0e722cf6625dc00037f061f2a673694))
* **characters:** level-1 character builder and phone sheet ([#44](https://github.com/JorisJonkers-dev/grimoire/issues/44)) ([0a412ce](https://github.com/JorisJonkers-dev/grimoire/commit/0a412ceb83b448c2bf8767bc268f733dd6f824da))
* **characters:** portraits and token icons ([#47](https://github.com/JorisJonkers-dev/grimoire/issues/47)) ([ce5aa68](https://github.com/JorisJonkers-dev/grimoire/commit/ce5aa68ef0a8b59d59300dbc20b8e42a4b431c6b))
* **compendium:** every SRD entry kind, 5e-bits cross-check and automation coverage ([#40](https://github.com/JorisJonkers-dev/grimoire/issues/40)) ([0f10fac](https://github.com/JorisJonkers-dev/grimoire/commit/0f10fac0f95843144452202b99ed0b784b542d21))
* **mcp:** live session tools with Action Log undo ([#69](https://github.com/JorisJonkers-dev/grimoire/issues/69)) ([521a6f9](https://github.com/JorisJonkers-dev/grimoire/commit/521a6f90474edbdf238646b6b4738c5bbe107e39))
* **mcp:** MCP server with lookup and prep tools, and undoable AI activity ([#68](https://github.com/JorisJonkers-dev/grimoire/issues/68)) ([c8bcfd0](https://github.com/JorisJonkers-dev/grimoire/commit/c8bcfd06d28bef24e458ca8df7f7e7213e6fab26))
* one deployable image with a who-am-i page ([#36](https://github.com/JorisJonkers-dev/grimoire/issues/36)) ([ceaa8ee](https://github.com/JorisJonkers-dev/grimoire/commit/ceaa8ee163bdddd2dd3a152b42ac32782c1958c8))
* **play:** area spells, surfaces and elevation ([#59](https://github.com/JorisJonkers-dev/grimoire/issues/59)) ([668b120](https://github.com/JorisJonkers-dev/grimoire/commit/668b120aaa476e87665de424b4ba3ddd8e11f943))
* **play:** attacks from the hotbar through Roll Cards to damage ([#55](https://github.com/JorisJonkers-dev/grimoire/issues/55)) ([fc65b52](https://github.com/JorisJonkers-dev/grimoire/commit/fc65b5263a0f0c5c474b9224d6607332ee59f590))
* **play:** combat with initiative, turns and the action economy ([#54](https://github.com/JorisJonkers-dev/grimoire/issues/54)) ([c2f31f4](https://github.com/JorisJonkers-dev/grimoire/commit/c2f31f47b658b854ce5de5991f35b6c3d14dfd65))
* **play:** dice engine, Roll Requests and the Roll Card ([#49](https://github.com/JorisJonkers-dev/grimoire/issues/49)) ([69ed94e](https://github.com/JorisJonkers-dev/grimoire/commit/69ed94e04c18227f074c71d0419f9b88b4c144ce))
* **play:** encounter zones with hidden creatures, perception and surprise ([#64](https://github.com/JorisJonkers-dev/grimoire/issues/64)) ([2ffac74](https://github.com/JorisJonkers-dev/grimoire/commit/2ffac74f3b369ade2d6afde28f371c91c14df571))
* **play:** exploration walking with path previews ([#53](https://github.com/JorisJonkers-dev/grimoire/issues/53)) ([30d1b4f](https://github.com/JorisJonkers-dev/grimoire/commit/30d1b4f0957f545767ac1e1e3ca7db78b3ff7c43))
* **play:** live Sessions with per-audience projections over WebSockets ([#51](https://github.com/JorisJonkers-dev/grimoire/issues/51)) ([96db5c4](https://github.com/JorisJonkers-dev/grimoire/commit/96db5c441495c2e381b2e4e2f3534db0ccf69a86))
* **play:** local maps with fog, light and sight ([#52](https://github.com/JorisJonkers-dev/grimoire/issues/52)) ([9cf525f](https://github.com/JorisJonkers-dev/grimoire/commit/9cf525f659aa78b6c8d0b43b7391fa4f113a8094))
* **play:** loot tables, inventories and the Party Stash ([#66](https://github.com/JorisJonkers-dev/grimoire/issues/66)) ([3487cb7](https://github.com/JorisJonkers-dev/grimoire/commit/3487cb781ada677c41adde58fc3dacd641dcd576))
* **play:** reactions with opportunity attacks, Shield and a timeout ([#57](https://github.com/JorisJonkers-dev/grimoire/issues/57)) ([5c71004](https://github.com/JorisJonkers-dev/grimoire/commit/5c710046b29a7834d1d3f06672c86686a7c2cdba))
* **play:** suggested enemy actions from Simple and Cunning tactics ([#56](https://github.com/JorisJonkers-dev/grimoire/issues/56)) ([829b493](https://github.com/JorisJonkers-dev/grimoire/commit/829b4935d90ab350742bcbae83b13bb4f7f25208))
* **play:** Table Display remote with camera, scenes, ping and blackout ([#60](https://github.com/JorisJonkers-dev/grimoire/issues/60)) ([5a65085](https://github.com/JorisJonkers-dev/grimoire/commit/5a65085f192122a2f9f994cafc1bceca7ad4777f))
* **play:** typed effects, conditions and the manual fallback ([#58](https://github.com/JorisJonkers-dev/grimoire/issues/58)) ([a594fec](https://github.com/JorisJonkers-dev/grimoire/commit/a594fece835c93289d6f518f9167e736903117e7))
* **play:** world map with locations, routes and travel legs ([#61](https://github.com/JorisJonkers-dev/grimoire/issues/61)) ([1baf433](https://github.com/JorisJonkers-dev/grimoire/commit/1baf433746f806906d3705c71ce57912c1b0d01d))
* **prep:** NPCs with revisions, diff and restore ([#48](https://github.com/JorisJonkers-dev/grimoire/issues/48)) ([af958eb](https://github.com/JorisJonkers-dev/grimoire/commit/af958eb5481852808ea8e8b009e886c2b58504ba))
* **prep:** random encounters with tables, pools and seeded checks ([#65](https://github.com/JorisJonkers-dev/grimoire/issues/65)) ([0a5b77e](https://github.com/JorisJonkers-dev/grimoire/commit/0a5b77ea00e9c90028036de2de95206deebe9b11))
* **prep:** settlements and shops with stock, trading and haggling ([#67](https://github.com/JorisJonkers-dev/grimoire/issues/67)) ([26ca1b2](https://github.com/JorisJonkers-dev/grimoire/commit/26ca1b28a740e6c38bb6b4243bf64dcb02df6034))
* **rules:** hex spatial core with movement and sight previews ([#50](https://github.com/JorisJonkers-dev/grimoire/issues/50)) ([309920d](https://github.com/JorisJonkers-dev/grimoire/commit/309920db04410b625a16d3d52c94fa0f851a2f2b))
* spells compendium from import to browser ([#39](https://github.com/JorisJonkers-dev/grimoire/issues/39)) ([717a5b9](https://github.com/JorisJonkers-dev/grimoire/commit/717a5b9aa3ef5e40b757b679057ebcd7a33872e6))
* Vue design system with tokens, fonts and core components ([#37](https://github.com/JorisJonkers-dev/grimoire/issues/37)) ([32f2f2a](https://github.com/JorisJonkers-dev/grimoire/commit/32f2f2a09dcfb8bd0289dcbfb4ff3fc6a9d609ea))
* walking skeleton through Go API, Postgres and Vue shell ([#34](https://github.com/JorisJonkers-dev/grimoire/issues/34)) ([3f2b1d7](https://github.com/JorisJonkers-dev/grimoire/commit/3f2b1d7b85998fce4a0956571bec4c23886394eb))


### Bug Fixes

* **web:** close the live socket when the session page closes, and isolate tests ([#63](https://github.com/JorisJonkers-dev/grimoire/issues/63)) ([1238ccc](https://github.com/JorisJonkers-dev/grimoire/commit/1238ccc2553d46aaf37d6ae8d1255de4ca1f75c8))

## Changelog
