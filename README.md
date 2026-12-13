# Medical Appointment No-Shows: Exploratory Data Analysis

An exploratory data analysis (EDA) of **110,527** medical appointment records from Brazil (`noshowappointments-kagglev2-may-2016.csv`) using Python, Pandas, Matplotlib, and Seaborn to understand dataset characteristics and factors associated with patients missing their appointments.

## Research Questions
1. What are the overall characteristics of the appointment dataset?
2. Which patient and appointment factors are associated with whether a patient shows up or misses their appointment?

## Data Wrangling & Cleaning
- **Age anomalies:** Replaced invalid `Age` values (`0` and `-1`) with the column mean.
- **Out-of-range values:** Dropped rows where `Handcap >= 2` to keep the indicator binary (`0` / `1`).
- **Column standardization:** Renamed misspelled or hyphenated columns (`No-show` → `No_show`, `Hipertension` → `Hypertension`, `Handcap` → `Handicapped`).
- **Feature trimming:** Removed `PatientId`, `AppointmentID`, `ScheduledDay`, and `AppointmentDay` for this feature-level analysis.

## Key Findings
After cleaning, the dataset contains **110,328** appointments: **88,050** patients showed up (**79.8%**) and **22,278** did not show (**20.2%**).

- **Age:** Patients aged **40–60** showed higher appointment attendance compared to younger and older groups, while older age groups booked fewer appointments overall.
- **Neighbourhood:** Clinic neighbourhood showed noticeable variation in both volume and attendance—**Jardim Camburi** recorded the highest patient volume alongside a comparatively low no-show rate.
- **SMS Reminders:** Patients who did not receive an SMS reminder had a higher show count and attendance share than those who received an SMS, flagging a counterintuitive pattern worth investigating further.
- **Demographics & Conditions:** Gender, Brazilian welfare scholarship (`Scholarship`), Diabetes, Hypertension, Alcoholism, and Handicapped status showed very similar show/no-show proportions across groups.

## Visual Highlights

### Dataset Feature Distributions
![Dataset Feature Distributions](images/dataset_overview.png)

### Attendance by Age & Neighbourhood
| Age Distribution | Neighbourhood Breakdown |
| :---: | :---: |
| ![Age Distribution](images/age_distribution.png) | ![Neighbourhood Distribution](images/neighbourhood_distribution.png) |

### SMS Reminder Comparison
![SMS Received Comparison](images/sms_received.png)

## Project Structure
```text
no-show-appointments-eda/
├── data/
│   └── noshowappointments-kagglev2-may-2016.csv
├── images/
│   ├── age_distribution.png
│   ├── dataset_overview.png
│   ├── neighbourhood_distribution.png
│   └── sms_received.png
├── notebooks/
│   └── no_show_appointments_analysis.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## How to Run Locally
1. Clone this repository and navigate into the folder:
   ```bash
   git clone https://github.com/<your-username>/no-show-appointments-eda.git
   cd no-show-appointments-eda
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook notebooks/no_show_appointments_analysis.ipynb
   ```

## Limitations
- This analysis is exploratory and observational; no formal statistical hypothesis tests were conducted, and findings reflect correlation rather than causation.
- External clinic-level context (such as neighbourhood population density, clinic capacity, or lead time between scheduling and appointment dates) is not included in the cleaned feature set.
