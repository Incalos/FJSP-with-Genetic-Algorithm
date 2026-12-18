# Flexible Job Shop Scheduling with a Genetic Algorithm (FJSP)

> **中文文档**: [README_CN.md](./README_CN.md) | **English Documentation**: README.md

This project uses a genetic algorithm (GA) to solve the flexible job shop scheduling problem (FJSP). The objective is to minimize the makespan $C_{\max}$ by jointly determining the machine assignment, processing sequence, start time, and completion time of each operation.

The implementation, example instance, algorithm settings, and visualizations are all provided in [FJSP_GA.ipynb](FJSP_GA.ipynb). The notebook can be executed one cell at a time or in its entirety.

## 1. Getting Started

Python 3.10 or later is recommended. Install NumPy, Matplotlib, and Jupyter Notebook, then open the notebook and execute the cells in order.

```bash
python -m pip install numpy matplotlib notebook
jupyter notebook FJSP_GA.ipynb
```

| File or directory | Description |
| --- | --- |
| `FJSP_GA.ipynb` | Instance definition, scheduling model, chromosome encoding and decoding, genetic algorithm, and visualizations |
| `README_CN.md` | Chinese user guide and explanation of the algorithm |
| `assets/` | Algorithm illustrations and example results |

## 2. Instance Configuration

### 2.1 Job Types and Processing Times

In Section 2 (`Instance Data`) of the notebook, `JOB_TEMPLATES` defines each job type as an ordered list of operations. Each operation is represented by a dictionary of eligible machines and their processing times.

The five operations of CKS201 are defined as follows.

```python
JOB_TEMPLATES = {
    "CKS201": [
        {1: 10, 2: 9},
        {3: 14, 4: 16},
        {5: 15, 6: 25, 7: 21},
        {8: 9, 9: 13, 10: 15, 11: 24},
        {12: 10},
    ],
    # Other job types are defined in the notebook.
}
```

For example, the first operation can be processed on machine $M_1$ in 10 minutes or on $M_2$ in 9 minutes. Machine IDs are one-based, and processing times must be positive. A machine omitted from an operation's dictionary is ineligible for that operation.

The dictionary representation makes it straightforward to add or remove operations, eligible machines, and job types. `FJSPInstance` also accepts dense processing-time matrices, with `9999` indicating an unavailable machine. `FJSPInstance.from_machine_choices()` converts the dictionaries into the internal matrix representation and validates machine IDs, processing times, and operation data.

### 2.2 Job Quantities and Machine Count

Section 10 (`Instance and Algorithm Settings`) uses the following configuration.

```python
job_counts = {
    "CKS201": 4,
    "CKS301": 4,
    "CKS401": 4,
    "CKS501": 3,
}
instance = create_demo_instance(job_counts, machine_count=20)
```

| Job type | Operations per job | Number of jobs | Total operations |
| --- | ---: | ---: | ---: |
| CKS201 | 5 | 4 | 20 |
| CKS301 | 8 | 4 | 32 |
| CKS401 | 6 | 4 | 24 |
| CKS501 | 7 | 3 | 21 |
| Total | | **15** | **97** |

The example comprises 20 machines, 15 jobs, and 97 operations. CKS201 and CKS301 use the original processing data. CKS401 and CKS501 are additional example job types whose processing times can be replaced with actual production data.

`create_demo_instance()` builds a scheduling instance from the specified job quantities. The properties `instance.job_count`, `instance.machine_count`, and `instance.operation_count` return the corresponding totals, while `instance.job_operations` maps each job ID to its number of operations. If `machine_count` is omitted, the machine count is inferred from the largest machine ID.

## 3. Genetic Algorithm Settings and Results

Configure the `GA` parameters in Section 10 and call `solve_fjsp()`. The current experiment uses the following settings.

```python
ga = GA(
    pop_size=500,
    max_iterations=300,
    crossover_probability=0.8,
    mutation_probability=0.3,
    machine_crossover_probability=0.5,
    machine_mutation_probability=0.95,
    max_mutation_jobs=10,
    max_mutation_candidates=24,
)

result = solve_fjsp(instance, ga, seed=42, progress_interval=10)
```

| Parameter | Value in the experiment | Description |
| --- | ---: | --- |
| `pop_size` | 500 | Population size |
| `max_iterations` | 300 | Maximum number of generations |
| `crossover_probability` | 0.8 | Probability of applying crossover to an individual |
| `mutation_probability` | 0.3 | Probability of applying mutation to an individual |
| `machine_crossover_probability` | 0.5 | Conditional probability of selecting machine-selection (MS) crossover |
| `machine_mutation_probability` | 0.95 | Conditional probability of selecting MS mutation |
| `max_mutation_jobs` | 10 | Maximum number of distinct jobs selected in operation-sequencing (OS) mutation |
| `max_mutation_candidates` | 24 | Maximum number of candidates evaluated per OS mutation, including the original solution |
| `seed` | 42 | Random seed |

The `GA` constructor defaults to a population of 400, a maximum of 100 generations, and a limit of four jobs per OS mutation. The experiment cell explicitly overrides these defaults. Setting `progress_interval=10` reports the best fitness found so far every ten generations.

`solve_fjsp()` returns a `ScheduleResult` containing the best chromosome (`chromosome`), makespan (`makespan`), best-so-far fitness history (`history`), complete schedule (`schedule`), and elapsed solution time (`elapsed_seconds`).

The recorded notebook run completed 300 generations and achieved a best makespan of **197 minutes**, with a solution time of 95.21 seconds. The solution quality depends on the scheduling instance, algorithm settings, and random seed. Execution time also depends on the computing environment.

Run the final two cells to display the Gantt chart and convergence plot directly in the notebook.

- **Gantt chart** — shows the operations assigned to each machine, with their corresponding jobs, start times, and completion times.

  ![Optimized production schedule](assets/gantt.png)

- **Convergence plot** — shows the best makespan $C_{\max}$ found so far over successive generations.

  ![Genetic algorithm convergence](assets/convergence.png)
