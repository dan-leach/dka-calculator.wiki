For the purpose of audit, units may request the data held by the DKA Calculator by emailing admin@dka-calculator.co.uk from an nhs.net or nhs.uk email. Requests for data for other purposes, or for regional or national level data, will require more detailed justification and will be approved at the discretion of the BSPED clinical or executive committee who may require supporting documentation such as ethics approval.

A log of data releases are kept: [view the log](https://github.com/users/dan-leach/projects/1).

Each data release will be provided to an nhs.net or nhs.uk email address only and will include a link to a secure password-protected download.

# Streamlined data release
By default data will be provided in a streamlined format, excluding episodes designated as for testing/training, and removing fields that are unlikely to be of use to most requestors such as digital/technical audit data. Streamlined data releases will combine duplicate records where more than one exists for the same patient within 24 hours. If a episode has associated retrospective audit data where this conflicts with prospective data, the retrospective data will be used.

A complete data release can also be provided if requested, but is likely to be less useful for clinical audit cases.

# Optimising the audit data for your patient cohort
Once you have your audit data you should consider optimising this data and then requesting a further data release. Use the dataGrade column to guide this process as per the points below.

## Data grade A
Data grade A episodes were created with an NHS number (or subsequently updated) creating a unique patientHash that allows deduplication of records relating to the same patient episode (same patient within 24 hours).
Data grade A episodes have had retrospective audit data provided.

No further optimisation is required, unless you need to alter any of the retrospective audit data.

## Data grade B
Data grade B episodes (as for data grade A) were created with an NHS number (or subsequently updated) creating a unique patientHash that allows deduplication of records relating to the same patient episode (same patient within 24 hours).
However, data grade B episodes have not had retrospective audit data submitted.

You should retrieve the patient notes and submit retrospective audit data (using the QR code on page 10 of the care pathway for episodes after 26th December 2025 to prefill many values and speed up this process, or alternatively via https://dka-calculator.co.uk/audit or by clicking the 'update' button from the landing page). If multiple auditIDs are listed in the deduplicatedAuditIDs column, any of these can be used to submit data - you only need to do this for once, not for every deduplicated record.

## Data grade C
Data grade C episodes were created without an NHS number and therefore cannot be deduplicated (multiple grade C records may related to the same patient episode). 

You should retrieve the patients notes and complete the retrospective audit process (via QR code, via https://dka-calculator.co.uk/audit or by clicking the 'update' button from the landing page) up to the point when you see the 'Patient hash added' alert. At this point the record for that auditID can be considered data grade B. You should also then continue to complete the retrospective audit data form, unless you have already done this for a duplicate auditID relating to the same patient episode.

If you have multiple auditIDs which relate to the same episode, all of these should have the audit process completed to the point the 'Patient hash added' alert is shown. It is not necessary to them complete the retrospective audit data form for more than one per patient episode.


## Data grade D
Data grade D episodes are unknown to the DKA Calculator and refer to episodes where a blank care pathway was used rather than generating a care pathway via the calculator.

You should check your local coding records for episodes of DKA. For any episodes identified that are not in the DKA Calculator data, create a retrospective episode by responding 'No' to 'Do you have an audit ID?' on the audit start page or visit https://dka-calculator.co.uk/create-retrospective-episode

## Once you've optimised your data
Once you believe your data is optimised, please request a further data release to confirm.

# Data fields
Not all data fields will be relevant for your project. For clarity you may prefer to delete the columns which are not useful to you.
For boolean (true/false) values, 1 = true, 0 = false.

1. episodeType - indicates if the episode was for a real patient or for testing/training purposes as indicated by the user
2. auditID - the six-character unique episode ID printed at the top of each page of the generated care pathway
3. retrospectivePatientHash - if the patientHash was generated retrospectively for audit purposes, this field will show the datetime this occurred. Otherwise will read 'null'
4. retrospectiveEpisode - if the episode was generated retrospectively for audit purposes, this field will show the datetime this occurred. Otherwise will read 'null'
5. appVersion - the application version used to generate the initial care pathway (includes the client version (website), API version (server logic), and ICP version (care pathway))
6. patientNumber - if an NHS number is provided then a unique patient hash is generated to allow deduplication of records. The patient hash is not released for security reasons and will appear instead as a patient number. Records with the same patient number relate to the same patient. When deduplicating records it is recommended that episodes more than 24 hours apart are presumed to be separate episodes and not deduplicated. If no patient hash was generated (no NHS number provided) then the field will show 'NULL'
7. legalAgreement - records that the user agreed to the legal disclaimer.
8. region - the network region of the treating centre
9. centre - the treating centre
10. clientDatetime - the datetime indicated by the user's browser at the time of submitting the initial care pathway generation request
11. serverDatetime - the datetime indicated by the server at the time of submitting the initial care pathway request
12. clientUseragent - a designator indicating the type of browser used to access the web application
13. clientIP - the IP address origin of the care pathway request
14. calculations - the output of the DKA Calculator logic
15. protocolStartDatetime - the start datetime for the DKA care pathway indicated by the user
16. patientAge - the patient age in decimal years as derived from the patient date of birth (which is not stored)
17. patientSex - the patient sex
18. pH - the blood pH at presentation
19. bicarbonate - the blood pH at presentation (optional)
20. glucose - the blood glucose at presentation (optional)
21. ketones - the blood ketones at presentation (optional)
22. weightLimitOverride - if the weight safety limit (+/- 2SD above or below the mean for age) was overridden by the user
23. use2SD - if, after initially overriding the weight safety limit, the function to automatically reduce the weight to 2SD above the mean for age was used
24. shockPresent - if the patient was clinically shocked at presentation
25. insulinRate - the starting insulin rate selected by the user
26. preExistingDiabetes - if the patient was known to have diabetes prior to this presentation (see also auditPreExistingDiabetes)
27. insulinDeliveryMethod - (if preExistingDiabetes = true) if the patient was using pen or pump insulin
28. ethnicGroup - the ethnic group of the patient [see more](https://www.ons.gov.uk/peoplepopulationandcommunity/culturalidentity/ethnicity/bulletins/ethnicgroupenglandandwales/census2021#ethnic-groups-in-england-and-wales) 
29. ethnicSubgroup - the ethnic subgroup of the patient (see more via link for ethnicGroup)
30. preventableFactors - a list of preventable factors felt to be relevant to the presentation at the time of generating the care pathway (see also auditPreventableFactors)
31. imdDecile - an IMD (Index of Multiple Deprivation) decile for the patient's postcode if this was provided (optional)

## Audit data fields
If retrospective audit data has not been submitted, these fields will just show 'NULL'. If multiple retrospective audit submissions were made, only the most recent one for a given episode is provided.

32. auditTableID - the row ID of the audit data in the database
33. auditProtocolEndDatetime - the datetime that the patient came off the DKA protocol
34. auditPreExistingDiabetes - if the patient was known to have diabetes prior to this presentation
35. auditPreventableFactors - a list of preventable factors felt to be relevant to the presentation at the time of submitting audit data
36. auditCerebralOedemaConcern - if there were any concerns about cerebral oedema during this episode of DKA
37. auditCerebralOedemaImaging - if there were signs of cerebral oedema on imaging (options: true, false, n/a (imaging not performed))
38. auditCerebralOedemaTreatment - what treatment was given for cerebral oedema
39. auditClientUseragent - a designator indicating the type of browser used to access the web application at the time of providing audit data
40. auditClientIP - the IP address origin of the audit data submission
41. auditAppVersion - the application version used to submit the audit data (includes the client version (website), API version (server logic), and ICP version (care pathway))
42. auditServerDatetime - the datetime the server received the audit data
