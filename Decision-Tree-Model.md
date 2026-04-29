# Two-Model Design

***


### 1. GPA Advisory Model
Input: GPA, Year, Major, Concentration
Output: Academic status category

Categories:
* URGENT_INTERVENTION
* FOUNDATIONAL_HABIT_BUILDING
* TARGETED_COURSE_RECOVERY
* SUSTAIN_AND_OPTIMIZE
* ACCELERATE_TO_OPPORTUNITIES

Purpose: determine academic state, not courses

***


###  2. Course Recommendation Model
Input: Year, Major, Concentration, Course Load
Output: Course strategy label + Courses selected based on probability

Categories:
* CONCENTRATION_AI
* CONCENTRATION_SOFTWARE
* CONCENTRATION_SECURITY
* CONCENTRATION_DATA
* CONCENTRATION_SYSTEMS
* PREREQ_CATCH_UP
* CHALLENGE_HEAVY_SEMESTER
* REBALANCE_LOAD
* FOLLOW_CORE_SEQUENCE
* ELECTIVE_EXPLORATION
* SENIOR_DESIGN_MODE

Purpose: determine course strategy type