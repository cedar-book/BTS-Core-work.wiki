# ****draft****
# BitShares Core Release 2.0.180203

### Assets



## Critical Bug Fixes
* Changed 'get_account_history' API call #628 (for issue #613)
* Fixed CLI `account_update` related commands #576
* Fixed `fee_refund_test fails` #615
* Port plugin sanitization code from Steem to BitShares #468 #660
* Implement grouped orders API plugin #662




## Features and Improvements
* Added `broadcast_transaction` method for broadcasting transaction signed by … #656
* Added `withdraw_permission` API calls #676
* Added API's to get `withdraw_permission` objects related to an account #611
* Added Output Boost and OpenSSL Version #579
* Added Ssl, Boost and websocket to Version commands #610
* Replace readline library, Issue 673 #685 (-for peer review. Submitted a PR to fc repo: bitshares/bitshares-fc#16 #17.)
* Fixed cull-small issue in `check_call_orders` #697
* Fixed broken HTTP headers in Elasticsearch requests #653
* Fixed #436 object_database created outside of witness data directory #689
* Fixed some more code sanitizer errors #644
* Issue491: Minor delta_debt amount check issue in `call_order_update_evaluator` #609
* Partially fixed Issue #151: CLI account caching #640
* Removed unused transaction_object.cpp #667
* Removed `by_feed_expiration` index from `asset_bitasset_data_object` #652
* Removed unused index.cpp file #638




## Contributors in this release:
* @abitmore
* @pmconrad
* @xeroc
* @oxarbitrage
* @jmjatlanta 
* @cifer-lee
* @aautushka 
* @ihla
* @marcialvieira



## SHA256 Checksum


