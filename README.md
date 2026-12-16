# SQL for Data Analysis
This is the repository for the LinkedIn Learning course SQL for Data Analysis. The full course is available from [LinkedIn Learning][lil-course-url].

![SQL for Data Analysis][lil-thumbnail-url] 

If you’re looking to get Structured Query Language into your application development, but your story is more prequel than SQL, you need to build a solid foundational knowledge of SQL analysis. In this course, instructor Nikiya Simpson starts with a quick review of SQL basics, then focuses on fundamental SQL queries used in beginning data analysis. Nikiya explains the importance of asking the right questions of your data, as well as how those questions translate into SQL. She also shows how these concepts can be used to derive quick insights from your data to help drive effective decision-making. Nikiya finishes the course by demonstrating how to incorporate queries into tools like Microsoft Power BI to help bring your data to life.

This course is integrated with GitHub Codespaces, an instant cloud developer environment that offers all the functionality of your favorite IDE without the need for any local machine setup. With GitHub Codespaces, you can get hands-on practice from any machine, at any time—all while using a tool that you’ll likely encounter in the workplace. Check out both Codespaces videos to learn how to get started.

## Instructions
This repository has folders for each of the videos in the course. Each folder corresponds to a chapter and the sample file mentioned in the videos.

## Setup
### 1. Open the environment (GitHub Codespaces, recommended)
1. Click **Code → Codespaces → Create codespace** on this repository (or open the folder in VS Code with the Dev Containers extension).
2. The dev container (`.devcontainer/`) builds automatically. It provides:
   - Python 3 with everything in `requirements.txt` preinstalled (pandas, SQLAlchemy, PyMySQL, Plotly, Dash, nbformat)
   - A MariaDB server and the `mariadb-client`
   - VS Code extensions: Python, Pylance, SQLTools and the SQLTools MySQL/MariaDB driver
3. Wait for the post-create step to finish (about 40 seconds). It creates the `mariadb` user and loads the **H+ Sport** database (`hplussport`) from `.devcontainer/H_Plus_Sports_MySQL.sql`.

### 2. Connect to the database
A SQLTools connection named **H+ Sport** is preconfigured in `.vscode/settings.json`:

| Setting  | Value       |
|----------|-------------|
| Server   | `127.0.0.1` |
| Port     | `3306`      |
| Database | `hplussport`|
| Username | `mariadb`   |
| Password | `mariadb`   |

Open the SQLTools sidebar, connect to **H+ Sport**, then open any `.sql` file and run it. You can also use the terminal:
```
mysql -h 127.0.0.1 -umariadb -pmariadb hplussport
```

### 3. Chapter-specific steps
- **Chapter 1:** open `HPlusSportERD.pdf` with a PDF viewer extension to see the database diagram.
- **Chapter 5 (dashboard):**
  1. Run `Chapter 5/Create View V_Orders.sql` once to create the `V_Orders` view.
  2. Open `Dashboard.ipynb` (or `Create A Dashboard.ipynb`) and install the suggested Python and Jupyter extensions when prompted.
  3. When asked to select a kernel, choose **Python Environments → the recommended Python 3 interpreter**.
  4. Run the cells. The notebook connects with `mysql+pymysql://mariadb:mariadb@localhost/hplussport`.
- To preview HTML files, install the **HTML Preview** or **Open in Default Browser** extension.

### Running locally without a dev container
Install MariaDB or MySQL and Python 3.9 or later, then:
```
pip install -r requirements.txt
mysql -uroot -p -e "CREATE DATABASE hplussport; CREATE USER 'mariadb'@'%' IDENTIFIED BY 'mariadb'; GRANT ALL ON *.* TO 'mariadb'@'%';"
mysql -umariadb -pmariadb < .devcontainer/H_Plus_Sports_MySQL.sql
```

## Tips
1. For Chapter 5, restart the kernel to stop the dashboard from running on port 8050.
2. If the database is empty after the codespace starts, re-run the load manually: `mysql -h 127.0.0.1 -umariadb -pmariadb < .devcontainer/H_Plus_Sports_MySQL.sql`.

## Instructor
Nikiya Simpson

Check out my other courses on [LinkedIn Learning](https://www.linkedin.com/learning/instructors/nikiya-simpson).

[lil-course-url]: https://www.linkedin.com/learning/sql-for-data-analysis-22645200?dApp=59033956&leis=LAA
[lil-thumbnail-url]: https://media.licdn.com/dms/image/D560DAQHW625ALPsQSQ/learning-public-crop_288_512/0/1689272470053?e=2147483647&v=beta&t=m-nlhw9I-NHTiW837dreat8J-H8Hhzrqv_bDBN3edVs
