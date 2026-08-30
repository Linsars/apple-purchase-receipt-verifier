# Changelog

## [0.1.1](https://github.com/Linsars/apple-purchase-receipt-verifier/compare/v0.2.0...v0.1.1) (2026-08-30)


### chore

* cut the 0.1.1 dependency and packaging release ([fae768f](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/fae768fef9811b189075c589894560a528095273))


### Features

* **apple-purchase-verification/java:** JWS + PKCS[#7](https://github.com/Linsars/apple-purchase-receipt-verifier/issues/7) verifiers, Java 8 ([ab46484](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/ab46484799cd567d97a6d2da2fabdc90a2c7a016))
* **apple-purchase-verification/java:** local verifyReceipt-compatible endpoint ([9929922](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/9929922cabcb9285cb1ed64c1427cbd4b129f626))
* **apple-purchase-verification/java:** scaffold Maven verifier lib ([e33d8e3](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/e33d8e38c053601088b5139de7af1e89c993a58f))
* **apple-purchase-verification/node:** JWS + PKCS[#7](https://github.com/Linsars/apple-purchase-receipt-verifier/issues/7) verifiers, zero deps ([44f143a](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/44f143a73647babbc031a0874b87c0671355dbb1))
* **apple-purchase-verification/node:** TypeScript migration + verifyReceipt endpoint ([c20c9ce](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/c20c9ce3ae5b06cfe2d1740f93f92660b4604f5f))
* **apple-purchase-verification/python:** JWS + PKCS[#7](https://github.com/Linsars/apple-purchase-receipt-verifier/issues/7) verifiers ([fe15cff](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/fe15cff784d5ab4fc7179f78af8c2192e12aac09))
* **apple-purchase-verification/python:** typing + verifyReceipt endpoint ([0817dfd](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/0817dfdc9dae92148e3209b1c4cf3d928190f450))
* **apple-purchase-verification/swift:** JWS + PKCS[#7](https://github.com/Linsars/apple-purchase-receipt-verifier/issues/7) verifiers ([fe10e0e](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/fe10e0e1613cb5a9d6cc34405223d1592e53a3b9))
* **apple-purchase-verification/swift:** verifyReceipt endpoint + receipt_type attrs ([20ff3a0](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/20ff3a04deb006c4b1628fa68bd2436a42ce99c4))
* **apple-purchase-verification:** prod-ready pass - license, CI, hardening, D11/D12 ([07d6f3b](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/07d6f3b487164bdfcb4427f801cc4dc59b74b5a2))
* **apple-purchase-verification:** verify genuine Apple receipts (public-fixture harvest) ([581da6d](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/581da6d9bf34d352b5394d9da447c14c35447bb3))
* **certs:** pin all three published Apple roots, adding Apple Root CA - G2 ([00e191b](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/00e191ba5623b0b91622778ffc330f06298685d0))


### Bug Fixes

* **apple-purchase-verification/java:** adversarial-review fixes + forward-compat attrs ([c9121d9](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/c9121d9bb4fc8441057b156ef1b83e2e11947207))
* **apple-purchase-verification/node:** fail-closed routing + unknown attributes ([9c799d6](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/9c799d640eb544fa868a6ef004860adbbe8156c2))
* **apple-purchase-verification/python:** fail-closed routing, strict CMS, helpers ([2349e99](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/2349e9959b6897bc21410177617d5f7308b3c2d9))
* **apple-purchase-verification/swift:** fail-closed routing, lenient x5c, unknown attrs ([6c315bc](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/6c315bcb11e29b0df5a27365cff52e1cd5efb917))
* **apple-purchase-verification:** close 5 LOW/INFO parity items from second review ([5898467](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/5898467892311f9f9204965bcb4957a883d74da4))
* **apple-purchase-verification:** close CRITICAL receipt-forgery hole + review findings ([f1a4ddb](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/f1a4ddbe519c6591abb9a1838ea9ab315eebf886))
* **apple-purchase-verification:** drop the production receipt fixture ([c24f9ce](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/c24f9ce5fd8dee3f40c2203bbbfa56dd092d2ab5))
* **ci:** detect newly published Apple roots, not just pinned-cert changes ([715f473](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/715f47345d011eed10c941791d0c91bcb2f84acf))
* **ci:** fail the root watch with a diagnosis when the PKI page changes shape ([3fc8674](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/3fc86741f238dd1c5b0a6626b66bf54b8e8e8dc1))
* **ci:** scope the new-root check to the PKI page's root section ([c56496e](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/c56496e5eceeecbdcbc402ea33194d898afa4105))
* **receipt:** contain a receipt date that overflows epoch millis ([d88d98d](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/d88d98dec469cb20e5c4c84e35222691b6b5d156))
* **receipt:** keep hostile input behind the declared exception type ([b626782](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/b6267826a5a5963ca6c913d7cbc74d665b4fa022))
* **release:** build node before publishing so the tarball has code in it ([61bee39](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/61bee399e806957c7eef2427e3da818daee21467))
* **swift:** stop a single receipt byte from killing the process ([feb8acd](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/feb8acdb68b63b365cdff74e82e0e4f98f6dda52))


### Build & Dependencies

* **deps-dev:** Bump org.apache.maven.plugins:maven-compiler-plugin ([8c14fe7](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/8c14fe7b821b96f16a94b1231400066135e69d28))
* **deps-dev:** Bump org.apache.maven.plugins:maven-compiler-plugin from 3.13.0 to 3.15.0 in /java ([a3f4547](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/a3f45478d1911ebc8070ab9a08bb705275639d99))
* **deps-dev:** Bump org.apache.maven.plugins:maven-gpg-plugin from 3.2.7 to 3.2.8 in /java ([126b9b2](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/126b9b25d8f8d3827d7ee641a8085c8fdc18888d))
* **deps-dev:** Bump org.apache.maven.plugins:maven-gpg-plugin in /java ([e0bc114](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/e0bc114f94cb7f51fd168d9fbc6a5f7a5b987af9))
* **deps-dev:** Bump org.apache.maven.plugins:maven-javadoc-plugin ([b261790](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/b261790182dec1eb2fe55e20179467f8e077ed78))
* **deps-dev:** Bump org.apache.maven.plugins:maven-javadoc-plugin from 3.11.2 to 3.12.0 in /java ([bdb2077](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/bdb207741dacf267f66192939fef015754e0f0d2))
* **deps-dev:** Bump org.apache.maven.plugins:maven-source-plugin ([549e41f](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/549e41f6b5b581279d927ae6f9caa84358f2acfa))
* **deps-dev:** Bump org.apache.maven.plugins:maven-source-plugin from 3.3.1 to 3.4.0 in /java ([6f91f9d](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/6f91f9d452c0963a787f04581a19ef89c131b728))
* **deps-dev:** Bump org.junit.jupiter:junit-jupiter from 5.11.4 to 5.14.4 in /java ([20dfff7](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/20dfff79616d67c02fba830e780cbbbf7e9425ee))
* **deps-dev:** Bump org.junit.jupiter:junit-jupiter in /java ([2fdbe8e](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/2fdbe8e68259796996c7f48ebe01bcdec37c6d18))
* **deps:** Bump com.fasterxml.jackson.core:jackson-databind from 2.18.2 to 2.22.1 in /java ([9967efd](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/9967efd1de04f6ca106660635e574c5f379d6445))
* **deps:** Bump com.fasterxml.jackson.core:jackson-databind from 2.22.1 to 2.22.2 in /java ([b0fc796](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/b0fc79662edab85e9339a77495857857ef3aeea1))
* **deps:** Bump com.fasterxml.jackson.core:jackson-databind in /java ([18ce6bc](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/18ce6bc9f58bdb2b2b2a0462844b1d3afd542d85))
* **deps:** Bump com.fasterxml.jackson.core:jackson-databind in /java ([cdb723c](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/cdb723c06bb6c6210dcd7dc367964fb5a2d45256))
* **deps:** Bump org.apache.maven.plugins:maven-surefire-plugin ([ade8f4e](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/ade8f4e1236c7a77340f7a55c7768f1e50805996))
* **deps:** Bump org.apache.maven.plugins:maven-surefire-plugin from 3.5.2 to 3.5.6 in /java ([9c9460d](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/9c9460d25a013a2494bd37a8d6b127a7285a6ea6))
* **deps:** Bump org.bouncycastle:bcpkix-jdk18on from 1.80 to 1.85 in /java ([4518370](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/4518370dd6e4d0a383578ca8aeefc0b194cc5ebf))
* **deps:** Bump org.bouncycastle:bcpkix-jdk18on in /java ([e5c4b45](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/e5c4b453bfde1713712eab67d7c6a754771d69b2))
* **java:** add Central-required metadata and a release profile ([70d2273](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/70d22732c45aae17099dfe0ee32ca2b03d61ca5b))
* **node:** add repository metadata and a package README ([c61d7ec](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/c61d7ec2f118996084bdec50f269f6291a0a9c1a))
* **node:** type against the Node 20 engines floor, not latest Node ([7aa178e](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/7aa178e87d67bc154bcb624815451ad18a34e9be))
* **swift:** move the package manifest to the repo root ([a843e47](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/a843e47d4dc094e0300fa6b2ee940cc9c4d2e806))
* **swift:** require Swift 6.1, which the swift-crypto fix pulls in ([ea62fad](https://github.com/Linsars/apple-purchase-receipt-verifier/commit/ea62fad5fadfd1c5c6b6f433f587271bea3b6c4a))

## [0.2.0](https://github.com/emindeniz99/apple-purchase-receipt-verifier/compare/v0.1.1...v0.2.0) (2026-08-15)


### Features

* **certs:** pin all three published Apple roots, adding Apple Root CA - G2 ([00e191b](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/00e191ba5623b0b91622778ffc330f06298685d0))


### Bug Fixes

* **ci:** detect newly published Apple roots, not just pinned-cert changes ([715f473](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/715f47345d011eed10c941791d0c91bcb2f84acf))

## [0.1.1](https://github.com/emindeniz99/apple-purchase-receipt-verifier/compare/v0.1.0...v0.1.1) (2026-08-15)


### chore

* cut the 0.1.1 dependency and packaging release ([fae768f](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/fae768fef9811b189075c589894560a528095273))


### Build & Dependencies

* **deps-dev:** Bump org.apache.maven.plugins:maven-compiler-plugin ([8c14fe7](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/8c14fe7b821b96f16a94b1231400066135e69d28))
* **deps-dev:** Bump org.apache.maven.plugins:maven-compiler-plugin from 3.13.0 to 3.15.0 in /java ([a3f4547](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/a3f45478d1911ebc8070ab9a08bb705275639d99))
* **deps-dev:** Bump org.apache.maven.plugins:maven-gpg-plugin from 3.2.7 to 3.2.8 in /java ([126b9b2](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/126b9b25d8f8d3827d7ee641a8085c8fdc18888d))
* **deps-dev:** Bump org.apache.maven.plugins:maven-gpg-plugin in /java ([e0bc114](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/e0bc114f94cb7f51fd168d9fbc6a5f7a5b987af9))
* **deps-dev:** Bump org.apache.maven.plugins:maven-javadoc-plugin ([b261790](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/b261790182dec1eb2fe55e20179467f8e077ed78))
* **deps-dev:** Bump org.apache.maven.plugins:maven-javadoc-plugin from 3.11.2 to 3.12.0 in /java ([bdb2077](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/bdb207741dacf267f66192939fef015754e0f0d2))
* **deps-dev:** Bump org.apache.maven.plugins:maven-source-plugin ([549e41f](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/549e41f6b5b581279d927ae6f9caa84358f2acfa))
* **deps-dev:** Bump org.apache.maven.plugins:maven-source-plugin from 3.3.1 to 3.4.0 in /java ([6f91f9d](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/6f91f9d452c0963a787f04581a19ef89c131b728))
* **deps-dev:** Bump org.junit.jupiter:junit-jupiter from 5.11.4 to 5.14.4 in /java ([20dfff7](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/20dfff79616d67c02fba830e780cbbbf7e9425ee))
* **deps-dev:** Bump org.junit.jupiter:junit-jupiter in /java ([2fdbe8e](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/2fdbe8e68259796996c7f48ebe01bcdec37c6d18))
* **deps:** Bump com.fasterxml.jackson.core:jackson-databind from 2.18.2 to 2.22.1 in /java ([9967efd](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/9967efd1de04f6ca106660635e574c5f379d6445))
* **deps:** Bump com.fasterxml.jackson.core:jackson-databind in /java ([cdb723c](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/cdb723c06bb6c6210dcd7dc367964fb5a2d45256))
* **deps:** Bump org.apache.maven.plugins:maven-surefire-plugin ([ade8f4e](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/ade8f4e1236c7a77340f7a55c7768f1e50805996))
* **deps:** Bump org.apache.maven.plugins:maven-surefire-plugin from 3.5.2 to 3.5.6 in /java ([9c9460d](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/9c9460d25a013a2494bd37a8d6b127a7285a6ea6))
* **deps:** Bump org.bouncycastle:bcpkix-jdk18on from 1.80 to 1.85 in /java ([4518370](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/4518370dd6e4d0a383578ca8aeefc0b194cc5ebf))
* **deps:** Bump org.bouncycastle:bcpkix-jdk18on in /java ([e5c4b45](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/e5c4b453bfde1713712eab67d7c6a754771d69b2))
* **node:** type against the Node 20 engines floor, not latest Node ([7aa178e](https://github.com/emindeniz99/apple-purchase-receipt-verifier/commit/7aa178e87d67bc154bcb624815451ad18a34e9be))
