# Muscle-Network-Basketball-dataset

This repository contains the processed and de-identified dataset associated with the manuscript:

**Non-linear Muscle Network Differentiates Basketball-associated Movement Sequences**  
Gaurav Seth, Rory O'Keeffe, Dannyelle Long, and Smita Rao

The dataset contains participant-level functional muscle network adjacency matrices and network metrics derived from lower-limb surface electromyography (sEMG) during functional and basketball-associated movement sequences.

## Repository contents

```text
Muscle-Network-Basketball-dataset/
│
├── README.md
└── PLOS_ONE_data.mat
```

## Dataset file

The main dataset is provided as a MATLAB `.mat` file:

```text
PLOS_ONE_data.mat
```

This file contains processed, de-identified data underlying the manuscript. It does **not** contain raw sEMG signals, raw kinematic data, raw kinetic data, or directly identifying participant information.

## Study overview

The study examined whether non-linear functional muscle networks can differentiate basketball-associated movement sequences and respond to increasing task complexity.

sEMG was recorded bilaterally from 16 lower-limb muscles in 13 healthy adult participants during functional tasks and basketball-specific movement sequences. Functional muscle networks were constructed using pairwise mutual information between sEMG signals. Network metrics were then extracted to summarize local and global intermuscular coordination.

## Participants

The dataset includes processed data from:

```text
13 healthy adult participants
```

Rows in the participant-by-task variables correspond to anonymous participant indices:

```text
Row 1  = Participant 1
Row 2  = Participant 2
...
Row 13 = Participant 13
```

No participant-identifying information is included in this shared dataset.

## Task structure

The shared dataset contains 11 tasks. These are grouped into three task families:

### Functional tasks

| Task label | Description |
|---|---|
| `walk` | Walking at a comfortable, self-selected pace |
| `drop` | Unilateral drop landing |
| `turn` | Abrupt 180-degree turn |
| `shuttle` | Shuttle run |

### Side-shuffle tasks

| Task label | Description |
|---|---|
| `side1` | Side-shuffle variation 1 |
| `side2` | Side-shuffle variation 2 |
| `side3` | Side-shuffle variation 3 |
| `side4` | Side-shuffle variation 4 |

### Post-up tasks

| Task label | Description |
|---|---|
| `post1` | Post-up variation 1 |
| `post2` | Post-up variation 2 |
| `post3` | Post-up variation 3 |


The order of tasks is stored in:

```matlab
Task_Labels
```

## Muscle/node structure

The muscle networks contain 16 nodes, corresponding to bilateral lower-limb muscles.

The order of muscles/nodes is stored in:

```matlab
Muscles_Labels
```

The muscle order in this dataset is:

| Node | Muscle label |
|---:|---|
| 1 | RF L |
| 2 | VM L |
| 3 | VL L |
| 4 | ST L |
| 5 | BF L |
| 6 | GA L |
| 7 | GMAX L |
| 8 | GMED L |
| 9 | RF R |
| 10 | VM R |
| 11 | VL R |
| 12 | ST R |
| 13 | BF R |
| 14 | GA R |
| 15 | GMAX R |
| 16 | GMED R |

Abbreviations:

| Abbreviation | Muscle |
|---|---|
| RF | Rectus femoris |
| VM | Vastus medialis |
| VL | Vastus lateralis |
| ST | Semitendinosus |
| BF | Biceps femoris |
| GA | Lateral gastrocnemius |
| GMAX | Gluteus maximus |
| GMED | Gluteus medius |
| L | Left |
| R | Right |

## Variables in `PLOS_ONE_data.mat`

| Variable | Size | MATLAB type | Description |
|---|---:|---|---|
| `Degree` | 13 x 11 | cell | Node-level degree values for each participant and task |
| `WCC` | 13 x 11 | cell | Node-level weighted clustering coefficient values for each participant and task |
| `GE` | 13 x 11 | double | Global efficiency value for each participant and task |
| `Muscle_Networks` | 13 x 11 | cell | Participant-level muscle network adjacency matrices for each task |
| `Muscles_Labels` | 16 x 1 | cell | Muscle/node labels in the order used for network metrics and adjacency matrices |
| `Task_Labels` | 1 x 11 | cell | Task labels in the order used for all participant-by-task variables |

## Variable details

### `Degree`

```matlab
Degree
```

`Degree` is a 13 x 11 cell array with the structure:

```text
participant x task
```

Each cell contains a 16 x 1 double vector.

```text
Degree{i,j} = 16 x 1 vector
```

where:

- `i` indexes participant
- `j` indexes task
- each row of the 16 x 1 vector corresponds to one muscle/node
- muscle/node order is given by `Muscles_Labels`

The values represent node-level degree values that have already been computed at the participant-task level by taking the mean across the two successful trials for that participant and task.

### `WCC`

```matlab
WCC
```

`WCC` is a 13 x 11 cell array with the structure:

```text
participant x task
```

Each cell contains a 16 x 1 double vector.

```text
WCC{i,j} = 16 x 1 vector
```

where:

- `i` indexes participant
- `j` indexes task
- each row of the 16 x 1 vector corresponds to one muscle/node
- muscle/node order is given by `Muscles_Labels`

The values represent node-level weighted clustering coefficient values that have already been computed at the participant-task level by taking the mean across the two successful trials for that participant and task.

### `GE`

```matlab
GE
```

`GE` is a 13 x 11 double matrix with the structure:

```text
participant x task
```

Each value is the global efficiency for a participant and task.

```text
GE(i,j) = global efficiency for participant i and task j
```

The values have already been computed at the participant-task level by taking the mean across the two successful trials for that participant and task.

### `Muscle_Networks`

```matlab
Muscle_Networks
```

`Muscle_Networks` is a 13 x 11 cell array with the structure:

```text
participant x task
```

Each cell contains a 16 x 16 double matrix.

```text
Muscle_Networks{i,j} = 16 x 16 adjacency matrix
```

where:

- `i` indexes participant
- `j` indexes task
- rows and columns correspond to the 16 muscles/nodes
- muscle/node order is given by `Muscles_Labels`

Each matrix represents the participant-level mutual-information-based functional muscle network for a given task. These matrices have already been computed at the participant-task level by taking the mean across the two successful trials for that participant and task.

## How to load the dataset in MATLAB

```matlab
load('PLOS_ONE_data.mat')
```

After loading, the workspace should contain:

```matlab
Degree
WCC
GE
Muscle_Networks
Muscles_Labels
Task_Labels
```

## Example MATLAB usage

### Access the task and muscle labels

```matlab
Task_Labels
Muscles_Labels
```

### Access degree values for Participant 1 during the first task

```matlab
degree_P1_task1 = Degree{1,1};
```

This returns a 16 x 1 vector, with muscle/node order given by `Muscles_Labels`.

### Access WCC values for Participant 1 during the first task

```matlab
wcc_P1_task1 = WCC{1,1};
```

This returns a 16 x 1 vector, with muscle/node order given by `Muscles_Labels`.

### Access global efficiency for Participant 1 during the first task

```matlab
ge_P1_task1 = GE(1,1);
```

This returns a scalar value.

### Access the muscle network adjacency matrix for Participant 1 during the first task

```matlab
network_P1_task1 = Muscle_Networks{1,1};
```

This returns a 16 x 16 adjacency matrix, with row and column order given by `Muscles_Labels`.


## Notes for reuse

- The dataset is shared as processed, de-identified data.
- The dataset is organized by anonymous participant index and task label.
- The degree and WCC variables store node-level values.
- The GE variable stores one global network value per participant and task.
- The muscle network variable stores 16 x 16 adjacency matrices for each participant and task.
- The order of tasks is defined by `Task_Labels`.
- The order of muscles/nodes is defined by `Muscles_Labels`.
- Raw sEMG, raw kinematic, and raw kinetic data are not included.

## Contact

For questions about the dataset, please contact:

**Gaurav Seth**  
Email: gs3823@nyu.edu
