# Flight and Data Processing

!!! abstract "Key Takeaways"
    - Turn-in point 2 of 4, due **one week after your group flies**, at 11:59 PM on the same
      weekday as your lab. Worth **5%** of your course grade (50 points), the largest piece of the
      project.
    - **Give the drone's SD card back to a TA.** A group that does not return it gets **0** on this
      whole turn-in, whatever else it turns in.
    - This is the only project turn-in that can be late, and only after you **talk with a TA** about it.
    - Most of the points are for **output**: processed products uploaded and raw data shared.
    - Be at **EB B122** by the start of your trip. The trip leaves on time, with or without you.
    - Have your permissions in hand before flight day. If you need LAANC, work it out with a TA
      ahead of time.

---

## Part 1 — Flight day

Your group flies **during its own lab time** in Week 12 or Week 13, on the drone you signed up for
on the sheet the TAs post on Canvas. You have **50 minutes** to leave EB B122, fly, and get back.

### Before flight day

- Proposal approved, and the flight plan built in the planner.
- **Permissions secured:** LAANC authorization through a TA if your site needs it, and the
  property owner's OK if the site is private or an active construction site.
- Weather forecast checked, including wind.

### On flight day

1. **Be at EB B122 by the start of your trip.** The TA checks you in and you pick up the drone. The
   trip leaves on time: a partner who is not there is left behind and gets 0 for attendance. If
   **neither** partner is there, the group gets 0 for attendance and has to find a new time to fly
   with a TA.
2. Travel to the site.
3. Brief your partner and the TA on the site and its hazards, then run the
   [Pre-Flight Checklist](../class_resources/flight_check_list/pre_flight/pre_general.md).
4. Fly the mission. Hold your roles.
5. Take any extra photos or ground measurements you planned.
6. Run the [Post-Flight Checklist](../class_resources/flight_check_list/post_flight/post_general.md)
   and head back to EB B122.
7. **Copy your photos off the SD card, then give the card back to a TA.** Do it at EB B122 before
   you leave, or on a lab computer with a TA the same week. The card belongs in the drone kit; the
   next group needs it.

!!! danger "No SD card back, no credit"
    The SD card must be back with a TA **before this turn-in is due**. If it is not, the group gets
    **0 out of 50** for Flight and Data Processing, even if everything else is turned in.

!!! warning "Write it down at the time"
    If you changed altitude, re-flew a line, waited out wind, or swapped a battery mid-mission, note
    it on site. You will need it for the memo.

### Flight record

- Date, trip time, and weather (wind and cloud).
- Settings actually flown, beside the ones you proposed.
- Number of photos collected.
- Anything that went wrong, and what you did about it.

---

## Part 2 — Processing

Process your photos in [Bentley iTwin Capture Modeler](../software/bentley_itwin.md), as in the
[Week 9 lab — Data Processing](../labs/5_data_processing.md). Start the same week you fly; processing
can take hours and the lab machines are shared. If you flew the Autel thermal drone, make your
temperature map with the [Thermal Quick Mosaic](../software/thermal_quick_mosaic.md), which the
instructor can also make for your group; [Thermal Mosaic in iTwin](../software/thermal_itwin.md)
works only for a flight planned for the thermal camera.

### Products

Produce at least **two** of the following, chosen to fit your project:

- An **orthomosaic** of the site.
- A **3D model** (mesh).
- A **digital surface model (DSM)** or **point cloud**.

Then make the measurement or observation your project needs: a length, an area, a count of stalls,
the extent of cracked pavement. Use [QGIS](../software/qgis_measurements.md) for measurements on the
orthomosaic, and set the project CRS to EPSG:32612 first.

### Check the result before you use it

[How Photos Become 3D](../gen_reading/sfm_workflow.md) explains why these happen:

- Holes over blank asphalt, water, or glass?
- Trees or poles that came out as blobs or webs?
- Blurry or doubled areas in the orthomosaic?
- Did aerotriangulation use most of your photos?

Note what you find. These go in the Limitations section of your memo.

---

## Turning it in

**Canvas**, one submission per group:

- [ ] Your **flight record**, as a PDF (everything in [Flight record](#flight-record) above).
- [ ] Your **proof of permission**: a screenshot of the LAANC approval, an email from the property
      owner, or one sentence saying why none was needed.
- [ ] **Processed products:** a screenshot of each product (at least two) with the whole site in
      view.
- [ ] **Your measurement or observation:** a screenshot, with the number and its units.
- [ ] **Problems found:** a sentence or two from [Check the result](#check-the-result-before-you-use-it).

**Raw data**, in the class shared folder (the link is on Canvas):

- [ ] A folder named for your project, holding **all the original photos** from the flight,
      unedited.

**SD card:**

- [ ] Handed back to a TA before the due date.

---

## Grading

**50 points total.** Both partners get the same score, except attendance, which is scored per
student.

**SD card gate:** if the drone's SD card is not back with a TA by the due date, the whole turn-in
scores **0**, before any of the rows below are counted.

| Criterion | Points | Full credit | Partial credit | No credit |
|---|---:|---|---|---|
| **Mission plan and permissions** | 5 | Flight matches the approved plan, changes recorded with reasons, permission shown, flight record complete | Flown, but changes unexplained, flight record thin, or permission proof missing (3) | Required permission not obtained, or no record (0) |
| **Flight attendance** *(per student)* | 10 | At EB B122 by the trip's start time and on site for the flight | — | Not at B122 when the trip leaves (0). If neither partner is there, the group must reschedule with a TA |
| **Processed products** | 25 | At least two products that fit the project, a measurement or observation made, and problems in the products noted | One product, or products with no measurement (15) | No processed products uploaded (0) |
| **Raw data shared** | 10 | Every original photo in the shared folder, in a folder named for the project | Some photos missing or folder hard to identify (5) | Not shared (0) |
