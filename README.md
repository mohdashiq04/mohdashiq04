![Mohamed Ashiq — Electronics and Instrumentation](./signals.svg)

# Hi, I’m Mohamed Ashiq 👋

I study **Electronics and Instrumentation Engineering**. I enjoy connecting sensors to software, and I’m learning full-stack development to build dashboards for live measurements.

[LinkedIn](https://www.linkedin.com/in/mohamed-ashiq-39bb30250) · [Email me](mailto:mohamedashiq016@gmail.com) · [Repositories](https://github.com/mohdashiq04?tab=repositories) · he/him

## Classroom automation concept

How can a lighting controller tell an empty classroom from a quiet exam hall? I’m exploring ways to keep the lights on when students are sitting still. One idea is to check a second signal, such as a doorway count, before switching the lights off.

## Python code sample

[**Row and column maxima**](https://github.com/mohdashiq04/MAGAMZINE/blob/main/README.md?plain=1)

My program finds the largest number in each row of a matrix and averages those numbers. It then repeats the calculation for the columns.

<details>
<summary>View the Python code</summary>

```python
def calculate_averages(matrix, R, C):
    max_in_rows = [max(row) for row in matrix]
    average_max_in_rows = sum(max_in_rows) / R
    max_in_columns = [max(matrix[i][j] for i in range(R)) for j in range(C)]
    average_max_in_columns = sum(max_in_columns) / C
    return average_max_in_rows, average_max_in_columns

R, C = map(int, input().split())
matrix = [list(map(int, input().split())) for _ in range(R)]
average_max_in_rows, average_max_in_columns = calculate_averages(matrix, R, C)
print(f"{average_max_in_rows:.2f}")
print(f"{average_max_in_columns:.2f}")
```

</details>

<details>
<summary>Check the input and output for a 2 × 3 matrix</summary>

```text
2 3
1 8 3
4 5 6
```

The first line gives the dimensions. The row maxima are 8 and 6, while the column maxima are 4, 8 and 6.

| Direction | Calculation | Output |
| --- | --- | ---: |
| Rows | (8 + 6) / 2 | `7.00` |
| Columns | (4 + 8 + 6) / 3 | `6.00` |

</details>

## Tools I use

| Area | Tools and languages |
| --- | --- |
| Electronics | Arduino, C, C++ |
| Data processing | Python |
| Web development | HTML, CSS, JavaScript |

I’m open to collaborating on Arduino projects, sensor dashboards and automation tools.
