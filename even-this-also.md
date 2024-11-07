# Product Architecture

## Activity 2: Functional Clustering

### Activity 2.1: Functional Clustering

| Paper Handling Unit      | Stamp Handling Unit       | Alert Unit           |
|--------------------------|---------------------------|-----------------------|
| Handle paper             | Handle stamps             | Indications          |
| Sense paper              | Sense stamp               | Process completion    |
| Hold/Release paper       | Store stamp               | Machine on/off       |
| Dispense paper           | Place stamp on paper      | Mishandling          |
| Grip paper               | Grip stamp                |                       |


# Activity 2.2: Subsystem List

| SL. No. | Subsystem            |
|---------|-----------------------|
| 1       | Paper Handling Unit   |
| 2       | Stamp Handling Unit   |
| 3       | Alert Unit            |

# Activity 3: Interaction Details

| Subsystem 1      | Subsystem 2 | Subsystem 3 |
|------------------|-------------|-------------|
| **Spatial**      | Yes         | No          |
| **Data**         | No          | Yes         |
| **Material**     | Yes         | No          |

| Subsystem 2      | Subsystem 1 | Subsystem 3 |
|------------------|-------------|-------------|
| **Spatial**      | Yes         | No          |
| **Data**         | No          | Yes         |
| **Material**     | No          | No          |

| Subsystem 3      | Subsystem 1 | Subsystem 2 |
|------------------|-------------|-------------|
| **Spatial**      | No          | No          |
| **Data**         | Yes         | Yes         |
| **Material**     | No          | No          |
****

