# Handover: AI-assisted wildlife detection article

Status on 24 December 2026: draft, not published. This page holds the full article text, the LinkedIn post and the open points.

## Where things are

- Repository: https://github.com/marcelorezende/terrafirme (static HTML, default branch `main`)
- Draft branch: `claude/ai-assisted-detection` ([compare with main](https://github.com/marcelorezende/terrafirme/compare/main...claude/ai-assisted-detection)). No pull request is open yet.
- Article source, which is the master copy: `pages/ai-assisted-wildlife-detection.html` ([raw HTML](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/pages/ai-assisted-wildlife-detection.html))
- The branch also links the article from `pages/blog.html`, `index.html` and `pages/biodiversity-monitoring.html`.
- This handover file is on its own branch, so that it is not merged into the website.

## Style

The language and structure follow IISD publications: plain, formal English for land managers and researchers, complete sentences of about 15 to 25 words, clear connectors, cautious claims and no em dashes. Follow the layout of `pages/under-the-oak.html`. "Assisted" is central: AI proposes detections and the ecologist verifies them.

## Open points for the author, Marcelo Rezende

1. Expert verification (Marcelo Rezende, 24 December 2026): the photos with animals were checked. The small bird of 24 September 2025 and the animal of 27 March 2025 could not be identified from the photos. Call the latter "unidentified animal". Still open: confirm whether any other candidates were checked. Do not invent figures.
2. Confirm that this camera is at the TerraFirme field station, as the text says.
3. Confirm the wording on the roughly 4,100 repeated detections, which the text says were not examined one by one.
4. Done: photos from the detector and stills from the test videos were added to the article on the draft branch, with no people visible.
5. Once the article is live, add its link to the LinkedIn post.

## Facts to keep consistent

- 68,446 photos, one every 10 minutes on a timer, 12 March 2025 to 17 July 2026, with none from 6 to 20 November 2025.
- About 4,100 repeated detections filtered as a group; 1,201 remaining candidates reviewed by Claude.
- 47 photos with animals: 38 sheep, 8 birds and 1 unidentified animal.
- Separate video test, not part of the photo counts: 41 videos from the film Under the Oak, already identified by the author. Animal detected in 40 (one Egyptian mongoose missed). Proposed species agreed with the author in 38. The camera clock was wrong, so do not print dates or times for these videos.
- The MegaDetector version and confidence threshold are not stated in the article and should be confirmed from the scan output before they are added.

---

# LinkedIn post (draft)

In this photo, AI marked the sheep. It also marked two boulders.

For 16 months, a camera at the TerraFirme field station in central Portugal took a photo every 10 minutes: 68,446 in total. I used AI to search them for animals. I call it AI-assisted detection, and the word "assisted" matters.

How it worked:

1. MegaDetector, a free, open-source model, scanned every photo.
2. Claude, an AI assistant, filtered out about 4,100 repeated false alarms, such as a pale boulder and rocks on the skyline. It then reviewed the 1,201 candidates that were left.
3. As a forester and ecologist with a PhD, I checked the photos with animals.

What we found: 47 photos with animals.

🐑 38 with sheep
🐦 8 with birds, species not identified
❓ 1 with an unidentified animal, just after midnight

As a test, I also ran the model on 41 videos of animals I had already identified, from wild boar to robins. It detected the animal in 40 and missed one Egyptian mongoose.

What it can't tell us:

- More than 96% of the candidates were false alarms, so raw detections are not results.
- The model did not mark every animal, and the repeated false alarms were filtered as a group, not one by one.
- The camera ran on a timer. These are chance sightings, not a measure of abundance.

AI made the search practical. Ecological expertise made the results usable.

The full article, with methods and limitations, is in the TerraFirme Field notes.

How do you verify AI results in your own fieldwork?

#Ecology #Forestry #WildlifeMonitoring #CameraTraps #AI

---

Article text follows (converted from the HTML).

Field notes · Article · Biodiversity

# AI-assisted wildlife detection: searching 68,446 camera photos in central Portugal

**Summary.** Wildlife cameras can produce more photos than one person can review. This article discusses how artificial intelligence (AI) was used to search 68,446 photos from the TerraFirme field station in central Portugal, and how supervised quality control by an expert can ensure accuracy and correct commission and omission errors by AI algorithms. Animals were found in 47 photos: 38 with sheep, 8 with birds and 1 with an unidentified animal. In a separate test on 41 videos in which the animals were already known, the model detected the animal in 40. AI made the search practical. However, expert verification was needed before the results could be accepted.

Marcelo Rezende, PhD · Forest engineer | December 2026 | 7 min read

Key messages

- AI can make large photo archives practical to search. In this case, it reduced 68,446 photos to 1,201 candidate images for closer review.
- More than 96% of these candidate images were false detections. The output of a detection model should therefore be verified before it is reported.
- In a test on 41 videos of animals that had already been identified, the model detected the animal in 40 and missed one Egyptian mongoose.
- A camera that takes photos at fixed intervals records animals by chance. Its photos can show that a species is present, but they do not provide an estimate of abundance.

![Slope with young trees in tree guards, scattered boulders and a rocky ridge on the skyline](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/wildlife-camera-view.jpg)

Part of the camera view on 21 November 2025. Fixed objects, such as a pale boulder and the rocks on the skyline, were repeatedly mistaken for animals.

## Introduction

Biodiversity monitoring is essential to understand how plants and animals interact at a site under restoration interventions. Ecological restoration, such as the work taking place at the TerraFirme field station, aims to bring back natural capital, including the dynamics between all the elements of the landscape: plants, animals and the land itself.

Wildlife cameras can support biodiversity monitoring, because they operate when nobody is present. However, they also produce large numbers of photos, many of which show no animal. Reviewing these photos by hand takes time that small restoration projects often do not have.

AI models can now carry out the first search. However, their results cannot be accepted without review. For example, models trained to classify species in one region often perform poorly in another [1]. For this reason, we describe our approach as AI-assisted: AI identifies the photos that may show an animal, and an ecologist verifies the results.

## Methods

A fixed camera at the field station took one photo every 10 minutes, day and night, from 12 March 2025 to 17 July 2026. It ran on a timer and had no motion trigger. No photos were taken from 6 to 20 November 2025. The full series of 68,446 photos was then processed in three steps.

1. **Detection.** All photos were scanned on a laptop with MegaDetector, a free and open-source model. It locates animals, people and vehicles in wildlife camera photos, but does not identify species [2].
2. **Filtering and first review.** Claude, an AI assistant, removed about 4,100 detections that recurred in the same places, where fixed objects had been mistaken for animals. It then examined the remaining 1,201 candidate images. In addition, it checked photos taken shortly before and after confirmed sightings.
3. **Expert verification.** The author, a forester and ecologist, checked the 47 photos with animals. The species of the birds were not identified, and one animal photographed at night could not be identified.

In addition, the model was tested on videos from another wildlife camera, placed at a different location. The test used 41 ten-second videos that also appear in the film [Under the Oak](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/under-the-oak.html), in which the author had already identified the animals. About one frame per second was scanned, and the detections were compared with these identifications. The videos are a separate data set and are not included in the photo counts.

## Results

Animals were found in 47 photos, or about 1 in every 1,450 photos taken. Sheep appeared in most of them.

| Animal | Photos | Notes |
|---|---|---|
| Sheep *(Ovis aries)* | 38 | Mostly from February to June 2026, sometimes with a shepherd in view |
| Birds, species not identified | 8 | Includes one very close to the camera on 24 September 2025 |
| Unidentified animal | 1 | Dark silhouette on 27 March 2025 at 00:10 |
| **Total** | **47** |  |

The sheep were photographed on 30 days, mostly before 11:00 or from late afternoon onwards. Most visits took place in 2026, although sheep were also recorded on 15 March and 28 December 2025. One animal could not be identified, because only its outline is visible.

![Flock of sheep grazing among young trees in tree guards, with red boxes around nine of the animals](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/detection-flock.jpg)

Sheep grazing among young trees on 20 April 2026. The red boxes mark what the model detected as animals. Several sheep in the flock have no box.

![Small bird with a black head, blurred, close to the camera, inside a red box](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/detection-bird.jpg)

A small bird close to the camera on 24 September 2025. The species could not be identified from the photo.

![Dark rounded shape behind a tree guard at night, inside a red box](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/detection-unidentified-animal.jpg)

Unidentified animal.

### Test on videos with known animals

The model detected the animal in 40 of the 41 videos. It missed one of the two videos of Egyptian mongoose, in which the animal is visible for less than one second. The detected animals ranged from wild boar to small birds such as robin.

| Animal | Videos | Detected |
|---|---|---|
| Wild boar *(Sus scrofa)* | 12 | 12 |
| Red fox *(Vulpes vulpes)* | 11 | 11 |
| Common blackbird *(Turdus merula)* | 6 | 6 |
| European robin *(Erithacus rubecula)* | 5 | 5 |
| Domestic dog *(Canis familiaris)* | 2 | 2 |
| Egyptian mongoose *(Herpestes ichneumon)* | 2 | 1 |
| Ferret *(Mustela sp.)* | 1 | 1 |
| Song thrush *(Turdus philomelos)* | 1 | 1 |
| Roe deer *(Capreolus capreolus)* | 1 | 1 |
| **Total** | **41** | **40** |

Identification was less reliable than detection. Claude proposed a species for each video, and its proposals agreed with those of the author in 38 of the 41 videos. The errors concerned the ferret, the song thrush and the roe deer, which was taken for a probable fox.

![Wild boar walking through oak woodland in daylight, inside a red box](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/detection-video-boar.jpg)

Wild boar in the test videos. The red box marks the detection of the model.

![Red fox facing the camera at night, inside a red box](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/detection-video-fox.jpg)

Red fox at night.

![Egyptian mongoose, small and partly hidden by grass, inside a red box](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/detection-video-mongoose.jpg)

Egyptian mongoose in low light. The model detected it in this video, but missed it in another.

## Discussion

### AI reduced the review to a manageable size

After detection and filtering, 1,201 candidate images remained, which is equivalent to less than 2% of the photos taken. Similar benefits have been reported elsewhere. In a study in British Columbia, Canada, the use of MegaDetector reduced the time needed for manual classification by a factor of about eight [3].

### Verification prevented misleading results

Fewer than 4 in every 100 candidate images showed an animal. The others were commission errors, in which the model marked something that was not an animal. If the detections had been reported without review, animals would have appeared to be far more frequent at the site than the photos show. Omission errors, in which an animal is missed, also occurred. The model did not mark every animal in a flock, and one photo of sheep was overlooked at first. It was found only because the photos taken around other sightings were checked.

![Sheep grazing beside a pile of pale boulders, with red boxes around the sheep and around two of the boulders](https://raw.githubusercontent.com/marcelorezende/terrafirme/claude/ai-assisted-detection/images/grove-gallery/detection-sheep-boulders.jpg)

Correct and false detections in the same photo, 18 April 2026. The model marked the sheep, but also two pale boulders at the top of the image.

### Ecological knowledge was needed to interpret the photos

Most of the animals recorded were not wildlife. The photos show a flock that is sometimes accompanied by a shepherd, and are therefore mainly a record of grazing. MegaDetector cannot make this distinction, because it does not identify species. The information is nevertheless useful for restoration, since [browsing by livestock can damage young trees](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/wocat-tree-protectors.html).

In addition, the low number of wild animals does not mean that they are absent. In 2022 and 2024, [a wildlife camera at the field station recorded 12 species in 120 videos](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/under-the-oak.html), including wild boar and red fox. However, the two sets of records were collected in different ways, and their counts should not be compared directly.

## Limitations

The results should be interpreted with caution, for six reasons.

- **Chance sightings.** With one photo every 10 minutes, many animals may pass without being recorded. In addition, the counts refer to photos and not to individuals, and the same flock may appear many times.
- **Missed animals.** Photos in which the model detected nothing were not reviewed systematically. The number of missed animals is therefore unknown.
- **Filtered detections.** The recurring detections, about 4,100 in total, were removed as a group and were not examined one by one. As a result, an animal in front of a fixed object could have been overlooked.
- **Scope of the verification.** The expert verification covered the 47 photos in the table. It did not measure how many animals were overlooked in the other candidate images.
- **Uncertain photos.** Four night photos that show only a bright spot were excluded, since the spot could be an eye or an insect.
- **Scope of the video test.** The videos were selected for a film because they show animals, often close to the camera. The model is therefore likely to perform less well on the time-lapse photos, in which animals are smaller and further away.

## Recommendations and next steps

### Recommendations for improvement

The limitations above point to five improvements for projects that use wildlife cameras with AI.

1. **Use a motion trigger alongside the timer.** A trigger records animals that pass between two scheduled photos, while the timer continues to document changes in the landscape.
2. **Keep the camera fixed.** A stable position makes it easier to separate animals from objects that are always in the scene. Branches close to the lens should also be removed.
3. **Measure omission errors.** An expert should review a random sample of the photos in which the model detected nothing, and of the detections that were filtered out.
4. **Record the checks.** Projects should state which photos were verified, by whom, and which were not checked.
5. **Use several cameras in a planned layout.** Estimates of abundance and diversity require a suitable survey design, and cannot be obtained from one camera on a timer.

### Next steps at the field station

At the TerraFirme field station, the results add to monitoring and protection measures that are already in place.

- Fixed routes are walked twice a year, in October and March, and wildlife cameras are used to record mammals and ground birds. The records are uploaded to iNaturalist, where the community confirms each identification, as described in the [monitoring protocol](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/biodiversity-monitoring.html).
- Young trees are protected from browsing with [guards, stakes and mulch](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/pages/wocat-tree-protectors.html). The sheep recorded in this series confirm that this protection is needed.
- The shepherd recorded in the photos is an integral part of the restoration effort. This includes awareness-raising on the importance of trees on farms for soil and water conservation.
- We are exploring ways to improve the monitoring system, so that it can track change over time and provide accurate estimates of abundance and diversity.

## Conclusion

AI can help small restoration projects to use large photo archives that they would not have time to review by hand. However, it does not replace the need for an ecologist or expert in local biodiversity to verify and interpret the results. With clear quality control and a better camera setup, the same approach can provide more complete records of the animals that use a site.

Question for readers

How do you verify AI results in your own fieldwork? [Share your experience →](https://github.com/marcelorezende/terrafirme/blob/claude/ai-assisted-detection/contact.dc.html)

## Sources

1. Beery, S., Morris, D. and Yang, S., “[Efficient pipeline for camera trap image review](https://arxiv.org/abs/1907.06772)”, arXiv:1907.06772, 2019.
2. MegaDetector, [project page and documentation](https://github.com/agentmorris/MegaDetector).
3. Fennell, M., Beirne, C. and Burton, A. C., “[Use of object detection in camera trap image identification: assessing a method to rapidly and accurately classify human and animal detections for research and application in recreation ecology](https://doaj.org/article/0ace75670ca4470c9a9be18572c2b496)”, *Global Ecology and Conservation*, vol. 35, e02104, 2022.
