| [home page](https://cmustudent.github.io/tswd-portfolio-templates/) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# The final data story
> [(https://preview.shorthand.com/kEjiryIDjh0gdavK)
](https://carnegiemellon.shorthandstories.com/snowbound-winter-on-the-way-to-campus/index.html)
# Changes made since Part II
> The biggest change between Part II and the final story was in what the story claims. My Part I outline assumed that "every way of getting to campus fails at once" in winter. The real data did not support that. Campus-area buses were on time about 57% of the time in October and about 63% in January, so winter is not their worst season, while crashes on snowy and icy roads rose from almost none to about 136 a month and 311 snow and ice requests rose from about 64 to about 1,220. The final story is built around that contrast: the hardest part of a winter commute is the walk to the stop and the drive, not the wait.

The interviews shaped the rest of the changes. One participant said some of the graphs were unclear, so I added a short caption under each chart that tells the reader how to read it and what to notice, and I added alt text to every chart so the story also works with a screen reader. The participant who walks to campus said that "the main roads get plowed first," and that unshoveled side streets and icy hills are the hardest part, so the walking section now names side streets and hills directly. The participant who drives said that seeing the bus stay consistent "makes me consider leaving my car on bad days," which confirmed that the bus finding was worth leading with; the commute plan now suggests the bus as the back-up for drivers on heavy-snow mornings.

I also finished items from my Part II list. The crash heat map now sits under the "By car" cards so readers can see the morning and evening clusters for themselves. Each step of the winter commute plan now links to its resource (PRT TrueTime, the Pitt and CMU shuttle pages, SafeRider, NightSafe Transit, and the City's snow and 311 pages). I corrected the wording of a pull quote, added a photo credit for Unsplash and Pexels, and published the story.

## The audience
> The story is written for graduate students in Pittsburgh who travel to campus in the university area, especially students facing their first or second Pittsburgh winter and students who do not drive. University staff who decide on shuttles and severe-weather policies are a secondary audience.

Three interviews helped me narrow the focus. I spoke with a bus rider from Squirrel Hill, a student who walks from North Oakland, and a student who drives from Shadyside. All three recognised the winter commute as a real problem; one summed it up as "The winter commute is hard!" The 7:40 a.m. opening matched the routine of the two participants with early classes or labs, and only partly fit the participant whose classes start at 10:00 a.m., so I kept the opening but framed it as one student's morning rather than everyone's. The two personas from Part II, a first-year bus rider and a second-year student who walks and sometimes drives, also kept me writing for someone who needs practical advice, not just statistics.

## Final design decisions
> The most important decision was rewriting the climax after the real data contradicted my outline. A headline that said buses "run late most often in the snowiest months" would have been more dramatic, but it would have been wrong. I learned to write headlines last, after looking at the data, and to treat a surprising result as the story rather than a problem.

My Part I sketch put snowfall and on-time performance on two different y-axes. I split them into two stacked panels that share the month axis, because two scales on one chart can suggest a relationship the reader cannot check. I avoided the same dual-axis style that appeared in the Shorthand template I started from.

The bus data is published by month, and the crash data has no exact dates, so a "heavy snow day versus normal day" comparison was not possible for every source. I compared a typical October with a typical January for all three ways of travelling, and used the 311 data, which does record dates, to show the busiest storm days.

The story uses a deep winter-blue theme. In the charts, one strong blue carries the main data, light blue gives context, and a single orange accent marks the key moment, such as the commute hours on the crash heat map.

Shorthand's built-in chart sections are only available on paid plans, so I placed my charts in the story as images and used Shorthand's scrolling photo sections and big-number cards to carry the motion and pacing instead.

## AI acknowledgements
> I used Claude (Anthropic) throughout the final project, within the course guidelines. Specifically, Claude helped me to:

1. refine my topic and draft the Part I outline, the data plan, and digital sketches
2. write a Python script that downloads and cleans the data and draws the charts, which I ran myself in Google Colab, and suggest design changes such as replacing the dual-axis chart
3. revise chart headlines and the story's main message after the real data showed that buses do not get worse in winter
4. draft the storyboard, interview questions, the winter commute plan, and find university and city resources for it
replace the template text in my Shorthand draft with my story text, and draft the text of this page.

I conducted the interviews myself, chose the photographs, uploaded the charts, made the final design and editing decisions in Shorthand, and reviewed and edited all of the text.

# Final thoughts
> The most surprising moment in the project was running the real data and finding that it contradicted my own outline. I expected the bus to be the villain of the story, however, instead it was the most consistent part of the winter commute. That made the story more useful because the participant who drives said the finding would make them consider leaving their car at home on bad days, which is exactly the kind of change I hoped the story could prompt.

If I had more time, I would rebuild the charts in Tableau Public so readers could pick their own bus route and explore the crash data by hour. I would also look into whether the 311 data has gaps in the 2022–23 and 2023–24 winters.

