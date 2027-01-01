# Student-Performance-Analytics
This project uses Python and SQL to explore student performance across courses, assessments, topics, and attendance records. A relational SQLite database is created and populated using CSV files.  The goal is to identify performance patterns and explore how data analysis can inform instructional decisions.

## Data Privacy

Student identities are excluded from the dataset to protect anonymity and maintain confidentiality.

### Outlier Detection and Data Inclusion Criteria

When evaluating student performance and the effectiveness of instructional support, it is important to account for differences in students' initial proficiency and engagement levels.

Two groups were identified for separate consideration:

**1. Students with High Initial Proficiency**

Students who demonstrated consistently high performance on initial assessments were considered separately due to limited opportunities for measurable improvement. Their existing proficiency could create a ceiling effect, potentially understating the effectiveness of instructional support when calculating average performance gains.

**2. Students with Insufficient Instructional Engagement**

Students with inconsistent participation or insufficient exposure to instructional activities were considered separately. Without adequate engagement, assessment results may not provide a reliable basis for evaluating the effectiveness of instructional support.

**Analytical Approach**

Rather than automatically removing these observations, students were evaluated against predefined inclusion criteria. Students meeting the criteria for sufficient instructional exposure and measurable learning needs were included in the primary intervention analysis. Excluded observations were retained for descriptive analysis where appropriate to maintain transparency and avoid unnecessary information loss.
