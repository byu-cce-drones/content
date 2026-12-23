# Final Project Overview

!!! abstract "Key Takeaways"
    - Everything from this semester comes together: pick a civil or construction engineering
      question, plan a flight for it, fly it, process the data, and report what you found.
    - You work in **groups of 2**.
    - The project has **four turn-in points**, worth **15%** of your course grade together. The
      [table below](#the-four-turn-in-points) lists exactly what to upload for each one.
    - Each turn-in builds on the one before it, so a late or weak proposal costs you later.
    - **Return the drone's SD card.** A group that does not gets **0** on Flight and Data
      Processing, the largest turn-in.

**Introduction slides:** [Slides](../slides/final_project.html) · [PDF](../slides/final_project.pdf) ·
[PPTX](../slides/final_project.pptx)

---

## What the project is

Imagine you have been hired as a contractor to fly a drone mission for a client: a city, a
contractor, a property owner. Your group will:

1. Identify a civil or construction engineering use for surveying with drones.
2. Plan a project to collect and analyze the data for that purpose.
3. Create a flight plan that fits the mission.
4. Execute the flight plan.
5. Process the data.
6. Present your project in class.
7. Write a brief technical memo that summarizes the results.

Anyone can produce an orthomosaic. What makes this an engineering project is that you can say who
needs the data, why you flew it the way you did, and what the data can and cannot be used for.

### Good project ideas

[Example Projects](project_ideas.md) has more, with notes on what went wrong for past groups.

- Pavement condition on a road or parking lot, and where repairs are needed.
- Room for more parking stalls, a trail, or a new structure on a site.
- The area of a roof, field, or paved surface, for example for a runoff calculation.
- The volume of a stockpile or the shape of a slope.
- Documenting progress on a construction site.

---

## The four turn-in points

| # | Turn-in | Weight | Points | Due |
|---|---|---:|---:|---|
| 1 | [Project Proposal](proposal.md) | 2.5% | 30 | **Before your Week 11 lab starts:** Lab A Tue Mar 16, 9:00 AM; Labs B and C Thu Mar 18, 8:00 AM |
| 2 | [Flight and Data Processing](flight_and_data_processing.md) | 5% | 50 | One week after your flight, 11:59 PM |
| 3 | [Project Presentation](presentation.md) | 2.5% | 30 | Slides by Wed Apr 21, 11:00 AM; present that day, 11:00 AM–1:00 PM |
| 4 | [Technical Memo](report.md) | 5% | 30 | Wed Apr 14, 11:59 PM |
| | **Total** | **15%** | | |

Turn everything in on **Canvas**, one submission per group. Each turn-in's page has a checklist of
exactly what to upload and the rubric it is graded on.

| Turn-in | What you upload |
|---|---|
| Proposal | One PDF (about one page) · the flight plan KMZ · your Mission Log · any permissions |
| Flight and Data Processing | Flight record PDF · proof of permission · product screenshots and your measurement · all raw photos in the class shared folder · **the SD card handed back to a TA** |
| Presentation | Slides (PDF or PPTX) |
| Technical Memo | One PDF |

The week-by-week plan is on the [Final Weeks Schedule](schedule.md). Weights are from the
[syllabus](../class_resources/syllabus.md). **Only Flight and Data
Processing can be turned in late, and only after you talk with a TA about it.** The proposal,
presentation, and memo cannot be late. See the
[syllabus late-work rule](../class_resources/syllabus.md#late-work).

---

## Groups and flights

- Groups are **2 students**. Both members get the same score, except on the presentation, where a
  student who does not present gets a zero.
- Each group flies **once, during its own lab time**, in Week 12 or Week 13. Half the groups in
  each lab time fly each week, one group per drone. You choose your week and drone on the sign-up
  sheet the TAs post on Canvas. Be at **EB B122** by the start of your lab; the trip leaves on time,
  and the 50 minutes cover travel, flying, and getting back.
- Your group works out what permissions the flight needs. If it needs LAANC authorization, a TA
  files it with you.
- Every flight has a certified TA or instructor supervising, and only one larger drone can be in the
  air per TA at a time.
- If you need more lab time to process your data, contact the TAs.

### Drones

One of each drone is available at a time:

| Drone | Use it for |
|---|---|
| **Mini** | Regular photos: orthomosaics, 3D models, areas, counts |
| **Thermal** (Autel) | Regular photos, plus thermal images: roofs, pavement, moisture |
| **Multispectral** | Vegetation health (NDVI), plus regular photos |

So each trip can fly at most three groups, one per drone. The thermal and multispectral drones are
in the most demand. **If your project only needs regular photos, plan on the Mini.**

---

## Software

Process your images with [Bentley iTwin Capture Modeler](../software/bentley_itwin.md) and measure
with [QGIS](../software/qgis_measurements.md), the same tools you used in the Week 9 and Week 4 labs.

---

## What good work looks like

- The project answers a question someone would actually ask.
- The flight plan is made **before** flying, and each setting has a reason.
- The mission runs smoothly, at a standard a client would accept from a contractor.
- The results are shown with clear figures, and the group says plainly what went wrong and what the
  data cannot support.

!!! tip "Check one number"
    It is not required, but the strongest projects compare one drone measurement against something
    measured another way: a taped distance, a stall count, or a dimension from a plan. Report the
    difference in your memo. See [Measurement Fundamentals](../gen_reading/measurement_fundamentals.md).
