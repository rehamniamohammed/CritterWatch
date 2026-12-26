# Licence and terms: MDV6-mit-yolov9-c

- Model ID: `MDV6-mit-yolov9-c`
- Model title: MDV6-mit-yolov9-c
- Creator/developer: Microsoft AI for Good Lab (AI4G)
- Rights holder (recorded): Microsoft AI for Good Lab (AI4G)
- Rights status: `verified`
- Rights record: `model-zoo-rights-adjudication-v1#18`
- Final hosting status: `hosted`
- Catalog hosting status: `hosted`
- Original source: https://raw.githubusercontent.com/microsoft/MegaDetector/main/README.md
- Terms evidence source: https://raw.githubusercontent.com/microsoft/MegaDetector/main/README.md
- Catalog weight terms: `MIT`
- Framework terms (separate from weight authority): none recorded
- Commercial use: `true`; status `allowed`
- Restrictions (recorded): attribution
- Conversion permission: `verified`
- Source version (catalog): v6
- Required attribution/reference (catalog): MegaDetector V6 MIT YOLO-MIT variant, Microsoft AI for Good Lab (AI4G); https://raw.githubusercontent.com/microsoft/MegaDetector/main/docs/model_zoo.md; weights DOI: https://doi.org/10.5281/zenodo.15398270

Frozen audit records (historical evidence, not a new grant or conversion run):

- Recorded weight terms: MIT
- Terms/conflicts: CITATION REPAIRED IN ROUND 3, on subarea-camera-trap-detectors-r3's finding. My first pass auto-derived this row's source URL from the catalog reference field and landed on doi.org/10.5281/zenodo.15398270 - a record whose metadata declares cc-by-4.0, i.e. a source that does not state the grant recorded here. That is the same 'cited source does not publish the claim' defect I enforced on contact rows and had not enforced on rights rows. The source that DOES state it, which the peer supplied and I verified, is microsoft/MegaDetector README l.423: 'The MegaDetector CODE in this repository is released under the MIT License. The MODEL WEIGHTS carry per-variant licenses, MIT, Apache-2.0, or AGPL-3.0 depending on the variant, so check the license of the specific model you deploy.' That sentence is first-party and expressly WEIGHTS-SCOPED, which is exactly what PASS-OPEN-SOURCE requires and what the peer's own suggested citation supplies. UNRESOLVED CONFLICT CARRIED: the rights holder's own client code fetches all nine variants from Zenodo 15398270, whose record-level field says cc-by-4.0. I read the per-variant weights-scoped statement as governing because that record is disproved as a per-file grant - it and 13357337 both blanket-license ULiege HerdNet checkpoints their depositor cannot relicense - but the conflict is real and a promotion consumer must see it.

Sparrow reproduces the recorded upstream terms; it does not relicense the model. A standard licence text is not itself evidence of a weight-owner grant. Framework licences do not supply that grant.


## Full standard text: MIT

Canonical licence reference: https://opensource.org/license/mit

MIT License

Copyright (c) <year> <copyright holders>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
