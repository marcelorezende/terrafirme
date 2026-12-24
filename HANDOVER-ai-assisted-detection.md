# Handover: AI-assisted wildlife detection article

Status on 24 December 2026: draft, not published. This page holds the full article text, the LinkedIn post and the open points.

## Where things are

- Repository: https://github.com/marcelorezende/terrafirme (static HTML, default branch `main`)
- Draft branch: `claude/ai-assisted-detection` ([compare with main](https://github.com/marcelorezende/terrafirme/compare/main...claude/ai-assisted-detection)). No pull request is open yet.
- Article source, which is the master copy: `pages/ai-assisted-wildlife-detection.html` ([raw HTML](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/pages/ai-assisted-wildlife-detection.html))
- The branch also links the article from `pages/blog.html`, `index.html` and `pages/biodiversity-monitoring.html`.
- This handover file is on its own branch, so that it is not merged into the website.

## Style

Plain, formal English for land managers and researchers, with short sentences and no em dashes. Follow the layout of `pages/under-the-oak.html`. "Assisted" is central: AI proposes detections and the ecologist verifies them.

## Open points for the author, Marcelo Rezende

1. Add the details of the expert verification: what was checked, the sample size and any error rate. Do not invent figures.
2. Confirm that this camera is at the TerraFirme field station, as the text says.
3. Confirm the wording on the roughly 4,100 repeated detections, which the text says were not examined one by one.
4. Animal photos from the detector are still to be added. The author has them. People should not be identifiable in them.
5. Once the article is live, add its link to the LinkedIn post.

## Facts to keep consistent

- 68,446 photos, one every 10 minutes on a timer, 12 March 2025 to 17 July 2026, with none from 6 to 20 November 2025.
- About 4,100 repeated detections filtered as a group; 1,201 remaining candidates reviewed by Claude.
- 47 photos with animals: 38 sheep, 8 birds, 1 possible wild boar (unconfirmed).
- The MegaDetector version and confidence threshold are not stated in the article and should be confirmed from the scan output before they are added.

---

# LinkedIn post (draft)

68,446 photos. 47 with animals.

For 16 months, a camera at the TerraFirme field station in central Portugal took a photo every 10 minutes. I used AI to search them for animals. I call it AI-assisted detection, and the word "assisted" matters.

How it worked:

1. MegaDetector, a free, open-source model, scanned every photo.
2. Claude, an AI assistant, filtered out about 4,100 repeated false alarms, such as a pale boulder and rocks on the skyline. It then reviewed the 1,201 candidates that were left.
3. As a forester and ecologist with a PhD, I verified the results and evaluated their accuracy before accepting them.

What we found:

🐑 38 photos with sheep, often with their shepherd
🐦 8 with birds
🐗 1 dark shape just after midnight, possibly a wild boar

What it can't tell us:

- More than 96% of the candidates were false alarms, so raw detections are not results.
- The model missed at least one photo of sheep, and the repeated false alarms were filtered as a group, not one by one.
- The camera ran on a timer. These are chance sightings, not a measure of abundance.

AI made the search practical. Ecological expertise made the results usable.

The full article, with methods and limitations, is in the TerraFirme Field notes.

How do you verify AI results in your own fieldwork?

#Ecology #Forestry #WildlifeMonitoring #CameraTraps #AI

---

Article text follows (converted from the HTML).

Field notes · Article · Biodiversity

# AI-assisted wildlife detection: finding 47 animal photos among 68,446

**Summary.** Wildlife cameras can produce more photos than one person can review. This article describes how artificial intelligence (AI) was used to search 68,446 photos from the TerraFirme field station in central Portugal, and how an ecologist verified the results. The search found 47 photos with animals: 38 with sheep, 8 with birds and 1 with a possible wild boar. AI made the search practical, while expert verification was needed before the results could be accepted.

Marcelo Rezende, PhD · Forest engineer | December 2026 | 5 min read

Key messages

- AI reduced the photos that needed individual review from 68,446 to 1,201, or less than 2% of the total.
- Most of these candidates were false alarms. Detections should therefore not be reported as results until they have been verified.
- A camera that takes photos on a timer records animals by chance. It cannot be used to estimate abundance.

![Slope with young trees in tree guards, scattered boulders and a rocky ridge on the skyline](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/wildlife-camera-view.jpg)

Part of the camera view on 21 November 2025. Fixed objects in the scene, such as a pale boulder and the rocks on the skyline, repeatedly triggered false detections.

## Introduction

Wildlife cameras operate when nobody is present, and can therefore record animals that are rarely seen during field visits. However, they also produce large numbers of images, most of which may show no animal at all. Reviewing them by hand takes time that small restoration projects often do not have.

AI models can now carry out the first search. Their accuracy varies between sites, however, and a model that performs well in one region can perform poorly in another [1]. We therefore describe our approach as AI-assisted: the software proposes, and an ecologist decides.

## Methods

A fixed camera took one photo every 10 minutes, day and night, from 12 March 2025 to 17 July 2026. No photos were taken from 6 to 20 November 2025. The camera ran on a timer and had no motion trigger. The full series of 68,446 photos was then processed in three steps.

1. **Detection.** All photos were scanned with MegaDetector, a free and open-source model that locates animals, people and vehicles in wildlife camera images. It does not identify species [2]. The scan ran on a laptop.
2. **Filtering and first review.** Claude, an AI assistant, removed about 4,100 detections that recurred in the same places, where fixed objects such as a boulder were mistaken for animals. It then examined the remaining 1,201 candidates, and also checked photos taken close in time to confirmed sightings.
3. **Expert verification.** The author, a forester and ecologist, verified the results and evaluated their accuracy before accepting them as final.

## Results

Animals were confirmed in 47 photos, or about 1 in every 1,450. Sheep accounted for most of them.

| Animal | Photos | Notes |
|---|---|---|

| Sheep *(Ovis aries)* | 38 | Mostly February to June 2026, often with a shepherd |
| Birds, species not determined | 8 | Includes one very close to the camera on 24 September 2025 |
| Possible wild boar *(Sus scrofa)* | 1 | Dark silhouette on 27 March 2025 at 00:10 |
| **Total** | **47** |  |

The sheep were usually photographed in the early morning or evening. Two earlier visits were recorded, on 15 March and 28 December 2025. The possible wild boar could not be confirmed, because only its outline is visible.

## Discussion

The main benefit of AI was to reduce the work to a manageable size. Fewer than 2% of the photos had to be examined individually. A study in British Columbia, Canada, also reported large savings: the use of MegaDetector reduced manual processing time by a factor of about eight [3].

The results also show why verification matters. Fewer than 4 in every 100 candidates showed an animal, and the others were false alarms. If the detections had been reported without review, the site would have appeared to have far more wildlife than was recorded. The model also made the opposite error. It missed at least one photo of sheep, which was found only because the photos around other sightings were checked.

Ecological knowledge is equally important for interpretation. The series shows a flock that is led across the land by a shepherd, which is a record of grazing rather than of wildlife. A detection model cannot make this distinction. For restoration, it is useful information, because [browsing by livestock can damage young trees](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/wocat-tree-protectors.html).

The low number of wild animals does not mean that they are absent. In 2022 and 2024, [a wildlife camera at the field station recorded 12 species in 120 videos](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/under-the-oak.html), including wild boar and red fox. The two sets of records were collected in different ways, and their counts should not be compared directly.

## Limitations

- **Chance sightings.** With one photo every 10 minutes, most animals that pass are not recorded. The counts describe photos, not individuals, and the same flock appears many times.
- **Missed animals.** Photos in which the model detected nothing were not reviewed systematically. The number of missed animals is therefore unknown.
- **Filtered detections.** The 4,100 or so recurring detections were removed as a group during filtering, and were not examined one by one. An animal in front of one of these objects could have been overlooked.
- **Uncertain images.** Four night photos that show only a bright spot were excluded, since it could be an eye or an insect.

## Conclusion

AI can make large image archives useful to small restoration projects, including archives that were not collected to study wildlife. It does not replace the ecologist. We recommend that projects using these tools take three steps: check the detections before reporting them, review a sample of the photos that the model considers empty, and state clearly what was not checked.

Question for readers

How do you verify AI results in your own fieldwork? [Share your experience →](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/contact.dc.html)

## Sources

1. Beery, S., Morris, D. and Yang, S., “[Efficient pipeline for camera trap image review](https://arxiv.org/abs/1907.06772)”, arXiv:1907.06772, 2019.
2. MegaDetector, [project page and documentation](https://github.com/agentmorris/MegaDetector).
3. Fennell, M., Beirne, C. and Burton, A. C., “[Use of object detection in camera trap image identification: assessing a method to rapidly and accurately classify human and animal detections for research and application in recreation ecology](https://doaj.org/article/0ace75670ca4470c9a9be18572c2b496)”, *Global Ecology and Conservation*, vol. 35, e02104, 2022.

[Also in Field notes**Under the Oak: camera-trap observations of wildlife in central Portugal →.** ](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/under-the-oak.html)
