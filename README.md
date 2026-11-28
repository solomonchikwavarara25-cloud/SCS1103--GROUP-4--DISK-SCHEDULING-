# SCS1103--GROUP-4--HARD DISK-DISK-SCHEDULING
# GROUP 4 CONTRIBUTIONS

## SCS1103 Group Project

| Member | Student Number | GitHub Username | Role |
|---|---|---|---|
| Solomon Chikwavarara | n02648532w| solomonchikwavarara25-cloud | project manager,testing and evaluation,presenter|
| Mukodza Taurai K|N02642099Y | Mukodza| Dataset Researcher |
| Panashe Chisango |N02651729S |Panashe2006| Programmer and System Designer |
| Kachafa Julius|N02655625D| Julius29 | Programmer |
| Bright Mudimu| N02651783C| brightm14| group_leader, writer and presenter |
| Tinashe T Macheza | N02652163J | Ti-nashe | Documentation and Evaluation |
| Tawanaishe B Chirenje | n02640892x |N02640892X| Testing and Evaluation |
| Makiwa Malvin| no2654040x | Malvin45 | Programmer and system designing|
| Hannah Hove|N02652892E|Hannah-06-beep | Testing and presenting|
| Kaopesh Chikwature | N02651006M | kaopesh7 | Research and Analysis |
| Sheunopa Chitauro | N02645487G | SheunopaChitauro | Programmer and system designing |
|Shalom Chihwenga |N02649597S |shalomc7 | Group leader and writer |
| Tadiwa Manzunzo| N02645209Y |ManzunzoTadiwa| system designer|
| Tafadzwa Chikuvire| N02651103C | tafadzwachikuvireg| Research|
| Mbaliyethu B Ncube | N02421972V| Mbaliyethu05 | Researcher |

## Research Question: 
How can different hard disk scheduling algorithms affect the time taken to retrieve university information from a simulated disk?

## Aim: 
To build a small simulator that compares hard disk scheduling algorithms using requests for university information

## Objectives:
- Implement the First Come First Served (FCFS), Shortest Seek Time First (SSTF) and SCAN disk scheduling algorithms in a simulator
- Run the algorithms on requests sequences taken from the Meta storage block traces (2023)
- To evaluate and compare the algorithms using total head movement and average seek distance, using FCFS as the baseline, and identify which algorithm performs best under the tested workloads

## Operating System Concept

This project is based on Disk Scheduling, which is part of Input/Output (I/O) Management in an Operating System.

Disk scheduling is the process of deciding the order in which disk I/O requests are serviced. When several programs request information from a hard disk, the operating system uses disk scheduling algorithms to determine which request should be handled first.

This project focuses on three algorithms:
- First Come First Served (FCFS): Processes requests in the order they arrive.
- Shortest Seek Time First (SSTF): Processes the request closest to the current disk-head position.
- SCAN: Moves the disk head in one direction, servicing requests along the way, before reversing direction.

The purpose is to understand how these algorithms affect disk-head movement and storage request performance.


## Dataset

The project uses the Meta Tectonic storage traces (2023),
associated with the Baleen dataset and hosted by Carnegie
Mellon University's Parallel Data Laboratory.
Dataset source:
https://ftp.pdl.cmu.edu/pub/datasets/Baleen24/

### Data Preparation
The dataset will be processed using Python.

- Keep GET/read operations only.
- Remove incomplete records.
- Sort requests by time.
- Select the first 1,000 requests.
- Map storage block positions to simplified
  cylinder numbers between 0 and 199.


### Why This Dataset?
The dataset provides recorded storage workloads that can be used to simulate storage request patterns rather than relying entirely on random data.


### Dataset Limitations
The dataset does not provide actual physical disk
cylinder positions or university student records.
Therefore, the mapped cylinder positions are estimates
used for simulation.

The results represent comparisons within a simplified
disk model and do not represent actual university
computer performance.

## Methodology
This project uses the Design Science Research (DSR)
methodology. This approach involves identifying a
problem, developing a solution and evaluating whether
the solution works.

The project follows six activities:

1. Problem Identification:
   Identify how inefficient disk scheduling can increase
   disk-head movement and delay data retrieval.

2. Objectives:
   Establish the objectives of comparing FCFS, SSTF
   and SCAN disk scheduling algorithms.
3. Design and Development:
   Develop a Python-based disk scheduling simulator
   that implements the three algorithms.

4. Demonstration:
   Run the simulator using storage request sequences
   prepared from the selected dataset and generated
   test workloads.

5. Evaluation:
   Compare the algorithms using performance measures
   such as total head movement, average movement per
   request, execution time and requests completed.

The project evaluates FCFS, SSTF and SCAN using the
same disk request sequences to ensure a fair comparison.

FCFS is used as the baseline algorithm.

Each algorithm will be evaluated using the following
performance measures:

1. Total Head Movement:
   Measures the total distance travelled by the disk head.
   Lower movement indicates better performance in the
   simplified model.

2. Average Head Movement:
   Measures the average distance travelled per request.

3. Execution Time:
   Measures how long the algorithm takes to process
   the requests in the simulator.

4. Requests Completed:
   Measures the number of requests successfully processed.

7. Communication:
   Present the findings through the research report,
   GitHub repository and group presentation.
## Development tools

The project uses the following tools:

- Python 3 - Programming language.
- Visual Studio Code - Development environment.
- Pandas - Data preparation and processing.
- Matplotlib - Graphs and visualisation.
- GitHub - Version control and collaboration.

## System process
The simulator follows this process:

1. Load disk requests.
2. Prepare and clean the data.
3. Set the initial disk-head position.
4. Select a scheduling algorithm.
5. Process the requests.
6. Calculate performance measurements.
7. Display comparison tables and graphs.
## Evaluation
## Testing Procedure

- Prepare ten request sequences for each workload.
- Run FCFS, SSTF and SCAN using identical inputs.
- Use the same initial disk-head position.
- Record the performance measurements.
- Compare the results using tables and graphs.
- Verify calculations against manually worked examples.### Testing Procedure

- Prepare ten request sequences for each workload.
- Run FCFS, SSTF and SCAN using identical inputs.
- Use the same initial disk-head position.
- Record the performance measurements.
- Compare the results using tables and graphs.
- Verify calculations against manually worked examples.
## Baseline and Success Criteria
FCFS serves as the baseline for comparing the
performance of SSTF and SCAN.

The simulator will be considered successful if:

- All three algorithms execute correctly.
- Calculated head movements match manually
  verified examples.
- All valid requests are processed successfully.
- Performance results are recorded and compared
  consistently.
- The results clearly demonstrate the differences
  between the three algorithms.

The algorithm with the lowest total head movement
will be identified for each tested workload.
## Evaluation Limitations
Execution time depends on the computer and its
background processes.

The simulator uses estimated cylinder positions
rather than actual physical disk positions.

Therefore, the findings represent performance
within the simplified simulation model and cannot
be treated as actual hard disk performance.

## Technologies used
- Python 3 – Programming language.
- Visual Studio Code – Development environment.
- Pandas – Data preparation and processing.
- Matplotlib – Data visualisation and graphs.
- Git – Version control.
- GitHub – Code hosting and group collaboration.
- CSV – Storing and exporting simulation results.

## How to Run the Simulator
There are 2 files. Disk scheduling main and simulator. Simulator is the algorithms core. Main contains the GUIs and routings to Simulator.
Now on to how it works:
we copy both files into Pycharm or Any python environment which has a library for Pyside6.
From there we go to our 'Main' file. in there we compile and run the code. we will have our GUI ready which offers animation for the disk scheduling algorithms and it also tests the movement of the disk head through multiple point.



