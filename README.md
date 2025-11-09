# Data File Descriptions

This document provides a one-by-one breakdown of the three data files, what they contain, and how they link together. This structure is the key to understanding your data.

---

## File 1: The Household File (`CMSE80HH25.csv`)

**What it is:** This is the "Household Profile" file. Each row represents one single household, and all information describes the household as a whole.

**What it Contains:** Household-level characteristics.

#### ID & Survey Keys (How you find the household)
*   `fsu_serial_no`: The serial number for the village or urban block.
*   `sample_hhld_no`: The serial number for the household within that block.
*   `schedule_id`, `survey_year`, `survey_code`: Administrative details about the survey.

#### Geography Keys (Where the household is)
*   `sector`: e.g., Rural/Urban.
*   `nss_region`: NSS Region code.
*   `district`: The district code.
*   `stratum`, `group`, `sub_stratum`, `fod_sub_region`: Sampling-related geographical codes.

#### Matching Covariates (What the household is like)
*   `household_size`: Total number of people.
*   `household_type`: Main source of livelihood (e.g., regular wage, casual labor).
*   `religion`: Household religion code.
*   `social_group`: Household social group (ST, SC, OBC, Others).
*   `usual_monthly_consumption_expenditure`: A proxy for the household's economic status (UMPCE).

#### Gateway Keys (Flags for other files)
*   `any_member_attending_school`: A 'yes' or 'no' flag.
*   `num_members_attending_school`: A count of students in the household.

---

## File 2: The Person File (`CMSE80PER25.csv`)

**What it is:** This is the "Household Roster" or "Census" file. Each row represents one single person.

**What it Contains:** A list of every person in every household. A household with 5 members will have 5 rows in this file.

#### Key Columns
*   `fsu_serial_no`: Links to the Household file.
*   `sample_hhld_no`: Links to the Household file.
*   `member_sl_no` (or `person_sl_no`): The unique ID for a person *within* their household.
*   `age`, `gender`: Demographic information.
*   `is_enrolled_school` (or similar): A "yes/no" flag indicating if the person is in school.

---

## File 3: The Student File (`CMSE80PERST25.csv`)

**What it is:** This is the "Student Expenditure Log." Each row represents one student and is a subset of the Person file.

**What it Contains:** Detailed expenditure data for students.

#### Key Columns
*   `fsu_serial_no`: Links to the Person file.
*   `sample_hhld_no`: Links to the Person file.
*   `member_sl_no` (or `person_sl_no`): Links to the Person file.
*   `student_current_level`: The student's class.
*   `student_school_type`: Type of school (e.g., government, private).
*   Expenditure Columns: `exp_school_total`, `exp_coaching_total`, etc.

---

## How The Files Interlink

The files are relational, linking from the general (household) to the specific (student).

### Household File → Person File

*   **Relationship:** One-to-Many.
*   **Description:** One row in the Household file links to *many* rows in the Person file (all the people in that household).
*   **Link using keys:** `fsu_serial_no` + `sample_hhld_no`.

### Person File → Student File

*   **Relationship:** One-to-One.
*   **Description:** A row for a student in the Person file links to *one* row in the Student file. A non-student will have no matching row.
*   **Link using keys:** `fsu_serial_no` + `sample_hhld_no` + `member_sl_no`.


---

## Understanding the 'Stratum' Column

The `stratum` column (often seen as `stratum`, `group`, or `second_stage_stratum_no`) is a core part of the survey's design and is crucial for analysis.

### What 'Stratum' Means

The stratum column is a grouping variable. It identifies which "bucket" the NSO placed a household into before the final sample was selected. For this education survey, the NSO created four groups (strata) to organize all households, referred to as Second Stage Strata (SSS).

### The Four Strata in Your Survey

A household's stratum is determined by its answers to two key questions:

1.  *Does anyone in the household (age 3+) currently enroll in school?* (Yes/No)
2.  *Is the household's economic status (UMPCE) above or below a certain cutoff?*

This results in the following four strata:

1.  **Stratum 1 (SSS 1):** Household has a student AND has high income (UMPCE > A).
2.  **Stratum 2 (SSS 2):** Household has a student AND has low income (UMPCE ≤ A).
3.  **Stratum 3 (SSS 3):** Household has NO student AND has high income (UMPCE > A).
4.  **Stratum 4 (SSS 4):** Household has NO student AND has low income (UMPCE ≤ A).

### Why This Column Is Important

The NSO used this stratification to ensure they interviewed enough students from different economic backgrounds. This method is called **stratified sampling**. They intentionally oversampled households with students.

*   From **Strata 1 & 2** (households *with* students): They selected **4 households** each.
*   From **Strata 3 & 4** (households *without* students): They selected **2 households** each.

> **What this means for your analysis:** You will have a large number of students in your dataset by design. The `second_stage_stratum_no` column is a pre-built flag that tells you "this household has a student and is high/low income," as defined by the NSO. It is a very powerful variable for your analysis.




# for Person level Data

