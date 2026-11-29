# Learning Analytics Dashboards for STEM Undergraduate Students and University Lecturers

## 1. Project Overview

This project focuses on the design and development of interactive Learning Analytics Dashboards using Microsoft Power BI to support data-driven decision-making in higher education.

The solution consists of two purpose-built dashboards: a **Student Dashboard** and a **Lecturer Dashboard**. Both dashboards transform academic performance, attendance, learning engagement and Higher-Order Thinking Skills (HOTS) data into meaningful visual insights.

The student-facing dashboard enables undergraduates to monitor their academic progress, identify areas for improvement and better understand their learning engagement. The lecturer-facing dashboard provides an overview of class performance, assessment outcomes and student risk indicators, supporting timely academic interventions.

The overall objective is to demonstrate how learning analytics can support improved student self-regulated learning, academic performance and evidence-based teaching practices.

## 2. Project Objectives

- Design interactive learning analytics dashboards for students and university lecturers.
- Monitor academic performance and assessment outcomes.
- Analyse student attendance and learning engagement.
- Evaluate Higher-Order Thinking Skills (HOTS) development.
- Identify students who may require additional academic support.
- Provide actionable insights to support academic monitoring and decision-making.
- Demonstrate the practical application of Business Intelligence in higher education.

## 3. Dashboard Solution

### 3.1 Student Learning Analytics Dashboard

The student dashboard provides an individual view of academic progress and learning engagement.

**Key features:**
- Academic performance monitoring.
- Attendance rate analysis.
- Overall HOTS achievement.
- Total study minutes and learning engagement.
- Academic performance trends.
- HOTS skill-level analysis.
- Course-wise performance comparison.
- Attendance distribution.
- Learning activity monitoring.
- Personalised learning recommendations.

**Purpose:** To encourage students to monitor their progress, identify learning gaps and take proactive steps to improve their academic performance.

![Student Dashboard](Student_Dashboard.png)

### 3.2 Lecturer Learning Analytics Dashboard

The lecturer dashboard provides an overview of student performance and academic progress across courses and assessments.

**Key features:**
- Total student population.
- Average class performance.
- Assessment pass rate.
- At-risk student monitoring.
- Students on track.
- Low attendance identification.
- Low HOTS achievement identification.
- Course-wise academic performance.
- Student risk monitoring.
- Missing and late submission analysis.
- Submission status monitoring.
- Course-wise HOTS achievement.
- Interactive filtering for academic analysis.

**Purpose:** To support lecturers in monitoring academic progress, identifying students who may need additional support and making informed academic decisions.

![Lecturer Dashboard](Lecturer_Dashboard.png)

## 4. Key Analytical Indicators

| Analytical Area | Key Indicators |
|---|---|
| Academic Performance | Average marks, weighted performance, pass rate |
| Attendance | Attendance rate, low attendance identification |
| Learning Engagement | Study minutes, LMS activity |
| Higher-Order Thinking Skills | HOTS achievement and skill-level performance |
| Academic Risk | At-risk students, students on track |
| Assessment Monitoring | Missing submissions, late submissions, submission status |

The indicators combine academic performance, learning behaviour and higher-order thinking measures to provide a broader understanding of student progress.

## 5. Technology Stack

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and data visualisation |
| Power Query | Data preparation, cleaning and transformation |
| DAX | Analytical measures and KPI calculations |
| Microsoft Excel | Dataset preparation and management |
| Data Modelling | Relationships between student, course, assessment and learning activity data |

## 6. Data and Analytical Approach

The project uses a synthetic academic dataset designed to represent a STEM undergraduate learning environment.

The dataset includes student information, courses, assessments, assessment results, attendance records, LMS activities and HOTS rubric scores.

The analytical workflow includes:

1. Dataset preparation and validation.
2. Data cleaning and transformation using Power Query.
3. Data modelling and relationship configuration.
4. Development of DAX measures and calculated indicators.
5. Design of interactive dashboard visuals.
6. Analysis of academic performance, attendance, engagement and HOTS.
7. Development of student-focused and lecturer-focused insights.

## 7. Student Risk Monitoring

The lecturer dashboard incorporates rule-based indicators to identify students who may require additional academic attention.

Illustrative thresholds are used for the prototype, including:

- Academic pass mark: 50%.
- Attendance threshold: 75%.
- HOTS achievement threshold: 50%.

These thresholds are demonstration assumptions and are not presented as official university academic policies.

The risk indicators are intended as early screening tools to support academic review, not as a validated predictive model or an automated decision-making system.

## 8. Repository Structure

```text
STEM-Learning-Analytics-Dashboard/
│
├── STEM_Learning_Analytics.pbix
│
├── Lecturer_Dashboard.png
├── Lecturer_Course_Performance.png
├── Lecturer_Risk_Monitoring.png
│
├── Student_Dashboard.png
├── Student_Academic_Performance.png
├── Student_HOTS_Analysis.png
│
└── README.md
```

## 9. Project Outcomes

This project demonstrates the application of Business Intelligence and Learning Analytics in higher education through two complementary dashboards.

The solution provides:
- A student-centred approach to academic progress monitoring.
- A lecturer-centred approach to class performance and student risk monitoring.
- Integrated analysis of academic performance, attendance, engagement and HOTS.
- Interactive visual reporting to support evidence-based academic decisions.
- A practical demonstration of Power BI, Power Query, DAX and data modelling skills.

## 10. Limitations and Future Improvements

The current solution is a prototype developed using synthetic data. Its indicators and illustrative thresholds require validation before deployment in a real university environment.

Potential future improvements include:

- Integration with real Learning Management System (LMS) data.
- Automated data refresh and scheduled reporting.
- Validation of academic risk indicators using historical student outcomes.
- Development of predictive models for student performance and academic risk.
- Student feedback and usability evaluation.
- Implementation of appropriate role-based access and data privacy controls.

## 11. Academic Context

This project was developed as part of postgraduate academic work in Business Analytics, exploring the design of learning analytics dashboards to support STEM undergraduate students and university lecturers.

The conceptual approach draws on learning analytics, self-regulated learning, formative assessment, Higher-Order Thinking Skills and information dashboard design.

---

**Project Category:** Learning Analytics | Business Intelligence | Data Visualisation

**Primary Tool:** Microsoft Power BI

**Data:** Synthetic academic dataset

**Project Type:** MSc Business Analytics Academic Project
