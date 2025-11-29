Lab: Hospital Waiting Room
In this lab, you will create a program to manage a hospital waiting room. Patients arrive at the
hospital and are added to a list. However, the list is not a simple first-come-first-served
queue: patients with more serious conditions are treated first, and those with minor injuries are
treated later.
You will create three classes: Condition, Patient, and Hospital.

1. Condition Class
Each Condition represents a type of medical problem. It has the following data members:
●
●
●
name (string): the name of the condition (e.g.,
"broken_arm")
priority (int): a number representing the urgency of the condition. 1 = highest
priority.
time (string): the time the patient was admitted with this condition in YYYY-MM-DD
HH:MM format (e.g.,
"2025-01-20 14:25").
Example Table:
Condition Priority Time
heart
attack 1 2025-01-20 14:25
_
broken
arm 6 2025-05-15 06:10_

2. Patient Class
Each Patient represents a person in the hospital. It has the following data members:
●
●
●
name (string): the patient’s name
id (int): the patient’s unique ID
condition (Condition): the patient’s current medical condition

3. Hospital Class
The Hospital class manages patients and their records.
Constructor:
Hospital(string patient_file, string triage_file)
●
●
Reads a CSV file of patients and adds them to the queue
Reads a CSV file of conditions and their priorities
Data members:
●
●
queue: a priority queue of patients
triage_list: a map of condition names to priority
Member functions:
void add_patient(string name, int id, string condition_name,
string datetime)
●
Adds a new patient to the queue
●
Uses the patient’s condition to determine priority
●
If two patients have the same priority, the patient admitted earlier goes first
Update patient record CSV when adding to queue:
●
●
Each patient has a CSV file named {patient_id}.csv storing their visit history
When a patient is added to the queue, add a new row with:
○
condition
○
○
datetime (admission time)
treated (set to false because they are still in the queue)
void treat_patient()
●
●
Removes the patient with the highest priority from the queue
Update the treated column to true in the patient’s records file
○
You can either rewrite the whole file or just update the last row
void save(string filename)
●
Saves the current patient queue list to a CSV file
Example CSV Files
patients
file.csv
_
name,id,condition,time
Phillip Lee,101,broken_arm,2025-05-20 06:10
triage
file.csv
_
name,priority
broken_arm,6
heart_attack,1
stroke,1
small_cuts,10
101.csv
condition,time,treated
minor_cut,2025-05-20 06:10,true
broken_arm,2025-11-05 11:30,false