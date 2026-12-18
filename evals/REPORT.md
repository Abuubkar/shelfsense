# Shelfsense eval report (dev split)

live run, 2026-12-18 20:55 UTC. Enrichment model `qwen2.5:7b-instruct` (enrich/2), query model `qwen3.5:2b-q4_K_M` (query/1), taxonomy 2021-09-21.

Written by `evals/run.py`; the numbers are in `evals/results/dev.json`.

## Gates

| Metric | Value | Gate | |
|---|---:|---|---|
| enrichment.leaf_accuracy | 0.8357 | >= 0.8 | pass |
| enrichment.hierarchical_f1 | 0.886 | >= 0.9 | **miss** |
| enrichment.candidate_recall | 0.9 | >= 0.97 | **miss** |
| enrichment.attribute_macro_f1 | 0.8933 | >= 0.85 | pass |
| enrichment.ungrounded_rate | 0.0458 | <= 0.05 | pass |
| enrichment.schema_validity | 0.9964 | >= 0.98 | pass |
| enrichment.products_per_hour | 629 | >= 400 | pass |
| parse.exact_match | 0.875 | >= 0.75 | pass |
| parse.slot_f1 | 0.8267 | >= 0.9 | **miss** |
| search.ndcg10 | 0.829 | >= 0.72 | pass |
| search.ndcg10_over_bm25 | 0.1167 | >= 0.08 | pass |
| search.zero_result_rate | 0.025 | <= 0.02 | **miss** |
| latency.rules_p95_ms | 2110 | <= 150 | **miss** |
| latency.llm_p95_ms | 3630 | <= 3000 | **miss** |
| latency.cache_p95_ms | 1876 | <= 180 | **miss** |

## Enrichment (280 products)

| | |
|---|---:|
| candidate recall | 0.9 |
| leaf accuracy | 0.8357 |
| hierarchical f1 | 0.886 |
| attribute macro f1 | 0.8933 |
| ungrounded rate | 0.0458 |
| unnormalized rate | 0.0646 |
| none rate | 0.0179 |
| error rate | 0.0036 |
| schema validity | 0.9964 |
| seconds per product | 5.72 |
| products per hour | 629 |
| tokens per second | 22.9 |

Seconds per product is model time (the recorded wall time of its model calls).

| Attribute | Precision | Recall | F1 | TP | FP | FN |
|---|---:|---:|---:|---:|---:|---:|
| color | 0.976 | 0.848 | 0.908 | 162 | 4 | 29 |
| material | 0.988 | 0.898 | 0.941 | 168 | 2 | 19 |
| gender | 1.000 | 0.556 | 0.714 | 10 | 0 | 8 |
| size | 1.000 | 0.935 | 0.967 | 29 | 0 | 2 |
| length | 1.000 | 0.881 | 0.937 | 52 | 0 | 7 |

| Products | Leaf accuracy |
|---|---:|
| absent | 1.000 |
| accessory | 0.714 |
| bundle | 0.700 |
| conflict | 0.875 |
| multi_use | 0.556 |
| non_english | 0.308 |
| rendered | 0.882 |

Depth-2 confusion (gold → predicted, off-diagonal):

| Gold | Predicted | n |
|---|---|---:|
| Apparel & Accessories > Shoes | Sporting Goods > Exercise & Fitness | 2 |
| Arts & Entertainment > Hobbies & Creative Arts | Hardware > Building Consumables | 2 |
| Home & Garden > Kitchen & Dining | Sporting Goods > Outdoor Recreation | 2 |
| Luggage & Bags > Backpacks | NONE | 2 |
| Luggage & Bags > Backpacks | Sporting Goods > Outdoor Recreation | 2 |
| Software > Computer Software | NONE | 2 |
| Apparel & Accessories > Clothing | Apparel & Accessories > Shoes | 1 |
| Apparel & Accessories > Clothing | NONE | 1 |
| Apparel & Accessories > Clothing | Sporting Goods > Exercise & Fitness | 1 |
| Arts & Entertainment > Hobbies & Creative Arts | Hardware > Tools | 1 |
| Arts & Entertainment > Hobbies & Creative Arts | Home & Garden > Fireplace & Wood Stove Accessories | 1 |
| Business & Industrial > Work Safety Protective Gear | Sporting Goods > Outdoor Recreation | 1 |
| Electronics > Audio | Vehicles & Parts > Vehicle Parts & Accessories | 1 |
| Electronics > Communications | Vehicles & Parts > Vehicle Parts & Accessories | 1 |
| Electronics > Video Game Console Accessories | Electronics > Electronics Accessories | 1 |
| Furniture > Office Furniture | Furniture > Chairs | 1 |
| Health & Beauty > Personal Care | NONE | 1 |
| Home & Garden > Lawn & Garden | Furniture > Chairs | 1 |
| Home & Garden > Lighting | Electronics > Electronics Accessories | 1 |
| Luggage & Bags > Backpacks | Apparel & Accessories > Clothing | 1 |
| Software > Computer Software | Furniture > Office Furniture | 1 |

Top confused leaf pairs:

| Gold | Predicted | n |
|---|---|---:|
| Hardware > Tools > Screwdrivers | Hardware > Tools > Tool Sets > Hand Tool Sets | 2 |
| Luggage & Bags > Backpacks | NONE | 2 |
| Software > Computer Software > Business & Productivity Software | NONE | 2 |
| Animals & Pet Supplies > Pet Supplies > Pet Collars & Harnesses | Animals & Pet Supplies > Pet Supplies > Pet Leashes | 1 |
| Apparel & Accessories > Clothing > Outerwear > Coats & Jackets | Apparel & Accessories > Clothing > Outerwear > Chaps | 1 |
| Apparel & Accessories > Clothing > Outerwear > Coats & Jackets | Apparel & Accessories > Clothing > Outerwear > Rain Suits | 1 |
| Apparel & Accessories > Clothing > Outerwear > Coats & Jackets | Apparel & Accessories > Shoes | 1 |
| Apparel & Accessories > Clothing > Outerwear > Coats & Jackets | Sporting Goods > Exercise & Fitness > Weighted Clothing | 1 |
| Apparel & Accessories > Clothing > Shirts & Tops | Apparel & Accessories > Clothing > Uniforms > Contractor Pants & Coveralls | 1 |
| Apparel & Accessories > Clothing > Underwear & Socks > Socks | NONE | 1 |
| Apparel & Accessories > Shoes | Sporting Goods > Exercise & Fitness > Cardio > Cardio Machines > Stair Climbers & Steppers > Stair Climbers | 1 |
| Apparel & Accessories > Shoes | Sporting Goods > Exercise & Fitness > Sport Safety Lights & Reflectors | 1 |
| Arts & Entertainment > Hobbies & Creative Arts > Arts & Crafts > Art & Crafting Materials > Craft Paint, Ink & Glaze > Art & Craft Paint | Hardware > Building Consumables > Painting Consumables > Paint | 1 |
| Arts & Entertainment > Hobbies & Creative Arts > Arts & Crafts > Art & Crafting Materials > Craft Paint, Ink & Glaze > Art & Craft Paint | Hardware > Building Consumables > Painting Consumables > Varnishes & Finishes | 1 |
| Arts & Entertainment > Hobbies & Creative Arts > Arts & Crafts > Art & Crafting Materials > Craft Paint, Ink & Glaze > Art & Craft Paint | Hardware > Tools > Paint Tools > Paint Strainers | 1 |

## Query parsing (80 queries)

Exact match (all filters right) 0.875, slot F1 0.827, keyword F1 0.936. Fast path 52.5%, degraded 0.0% ({'llm': 38, 'rules': 42}). Model time p50 0 ms, p95 1404 ms; on the model path p50 1359 ms, p95 1536 ms.

| Slot | F1 | TP | FP | FN |
|---|---:|---:|---:|---:|
| colors | 0.714 | 5 | 2 | 2 |
| exclude_colors | 0.000 | 0 | 0 | 0 |
| materials | 0.895 | 17 | 2 | 2 |
| exclude_materials | 0.000 | 0 | 0 | 3 |
| price_min | 0.000 | 0 | 0 | 0 |
| price_max | 1.000 | 3 | 0 | 0 |
| gender | 1.000 | 5 | 0 | 0 |
| size | 0.500 | 1 | 1 | 1 |

Wrong parses:

| Query | Source | Got | Wanted |
|---|---|---|---|
| mesh office chair under $200 | llm | price_max=20000 | price_max=20000 materials=mesh |
| yellow cordless drill | llm | (none) | colors=yellow |
| wooden prayer beads | rules | (none) | materials=wood |
| gold binoculars | llm | (none) | colors=gold |
| safety gloves size XXL | llm | size=US XXL | size=alpha XXL |
| office chair no leather | llm | materials=leather | exclude_materials=leather |
| water bottle not plastic | llm | materials=plastic | exclude_materials=plastic |
| coffee table no glass | llm | (none) | exclude_materials=glass |
| red wing boots | llm | colors=red | (none) |
| pink floyd vinyl | llm | colors=pink | (none) |

## Search (80 queries over 400 golden products)

nDCG@10 by tier: {'head': 0.9789, 'torso': 0.8309, 'tail': 0.5813}.

| Configuration | nDCG@10 | MRR | Zero results |
|---|---:|---:|---:|
| BM25 only | 0.7123 | 0.7509 | 18.8% |
| vector only | 0.8572 | 0.8765 | 0.0% |
| hybrid, min-max (shipped) | 0.8761 | 0.8766 | 0.0% |
| hybrid + rerank, min-max (shipped) | 0.8780 | 0.8634 | 0.0% |
| hybrid, min-max, BM25 floor 0 | 0.8789 | 0.8784 | 0.0% |
| hybrid + rerank, min-max, BM25 floor 0 | 0.8791 | 0.8655 | 0.0% |
| hybrid, l2 | 0.8733 | 0.8630 | 0.0% |
| hybrid + rerank, l2 | 0.8784 | 0.8645 | 0.0% |
| hybrid, z-score | 0.8779 | 0.8828 | 0.0% |
| hybrid + rerank, z-score | 0.8782 | 0.8645 | 0.0% |
| hybrid, RRF (rank 60) | 0.8786 | 0.8828 | 0.0% |
| hybrid + rerank, RRF (rank 60) | 0.8779 | 0.8645 | 0.0% |
| hybrid + rerank + parsed filters (shipped) | 0.8290 | 0.9004 | 2.5% |

Lowest nDCG@10 (shipped configuration):

| Query | Tier | nDCG@10 |
|---|---|---:|
| backpak for kids | tail | 0.000 |
| red wing boots | tail | 0.000 |
| pink floyd vinyl | tail | 0.000 |
| office chair no leather | tail | 0.076 |
| water bottle not plastic | tail | 0.087 |
| bag to carry a laptop and books | tail | 0.253 |
| mens hiking boots size 10 | torso | 0.471 |
| teliscope | tail | 0.493 |
| raincoat womens | tail | 0.535 |
| yellow cordless drill | torso | 0.593 |

## Index versions (served: `products_v2`)

| Version | nDCG@10 (shipped path) | MRR | Zero results | BM25 only | Hybrid + rerank | Head / torso / tail |
|---|---:|---:|---:|---:|---:|---|
| `products_v1` | 0.8275 | 0.9004 | 2.5% | 0.7103 | 0.8760 | 0.977 / 0.830 / 0.580 |
| `products_v2` | 0.8290 | 0.9004 | 2.5% | 0.7123 | 0.8780 | 0.979 / 0.831 / 0.581 |

Queries whose nDCG@10 moved on `products_v1` (4):

| Query | Tier | `products_v2` | `products_v1` |
|---|---|---:|---:|
| backpack | head | 0.950 | 0.892 |
| coffee table no glass | tail | 0.922 | 0.898 |
| wooden prayer beads | torso | 0.984 | 0.962 |
| skillet | head | 1.000 | 0.990 |

## Search latency (1000 searches on the catalog, live)

| Parse path | Searches | p50 ms | p95 ms |
|---|---:|---:|---:|
| cache | 313 | 510 | 1876 |
| llm | 38 | 2230 | 3630 |
| rules | 649 | 170 | 2110 |
