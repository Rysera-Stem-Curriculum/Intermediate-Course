# Intermediate Course - Rysera STEM Curriculum

Welcome to the official curriculum repository for **Intermediate Course**. This repository serves as the single source of truth for all course materials, lecture notes, code snippets, quizzes, and project guidelines.

---

## 👥 Course Team

* **Lecturer(s):** Agra Navaratne, Rivikula Fernando, Savinu Anusara, Induwara Illukkumbura, Dewmina Wijekoon
* **Instructor(s):** Kusal Pabasara
* **Course Reviewer(s):** TBD
---

## 🔗 Quick Links

* **Course Slide Deck:** [Canva Presentation Link Here]


---

## 📝 Format Standards

To maintain consistency across all Rysera STEM courses, please adhere to the following formatting standards:

* **Lecture Notes:** All lecture notes must be written in **Markdown (`.md`)**. 
* **Mathematical Equations:** Use **embedded LaTeX** within your Markdown files. GitHub natively supports this via MathJax. Wrap block equations in `$$` (e.g., `$$E=mc^2$$`) and inline math in `$` (e.g., `$x=2$`).
* **Quizzes:** All weekly quizzes must be formatted using the **GIFT format (`.gift`)** to easily import them into our Learning Management System.
* **Code:** Use Jupyter Notebooks (`.ipynb`) or standard scripts (`.py`, `.cpp`, etc.) for code snippets. *Please clear all notebook outputs before committing.*

---

## 📂 Repository Structure

The curriculum is organized into weekly modules and keystone projects. Below is a representative directory structure showcasing a single week:

```text
📦 [course-repo-name]
 ┣ 📜 README.md
 ┣ 📜 module_outline.md
 ┣ 📜 curriculum_description.md
 ┣ 📂 Week_01
 ┃ ┣ 📜 lecture_note.md
 ┃ ┣ 📜 activity_book.pdf
 ┃ ┣ 📜 quiz.gift
 ┃ ┗ 📂 Code_Snippets
 ┃   ┣ 📜 notebook_1.ipynb
 ┃   ┗ 📜 script.py
 ┣ 📂 Keystone_Project
 ┃ ┣ 📜 project_description.md
 ┃ ┣ 📜 submission_guidelines.md
 ┃ ┗ 📜 evaluation_criteria.md
 ┗ 📜 [Other Files/Folders]
```

### Folder Breakdown
* **`module_outline.md` & `curriculum_description.md`**: High-level overviews of the course objectives, prerequisites, and learning outcomes.
* **`Week_XX` Folders**: Contain the core learning materials for that specific week, including lecture notes, optional activity books, the weekly quiz (in GIFT format), and a dedicated folder for code snippets.
* **`Keystone_Project` Folder(s)**: Contains all materials related to the final/major projects, outlining what the students need to build, how to submit it, and how it will be graded.

---

## 🛠️ How to Make Amendments

To maintain the quality and consistency of Rysera STEM curriculums, all changes and updates must go through a peer-review process. **Direct pushes to the `main` branch are restricted.**

### Workflow for Contributors (Lecturers & Instructors)

1.  **Create a New Branch:**
    Before making any changes, create a new branch from `main`. Use a descriptive naming convention for your branch:
    ```bash
    git checkout -b update/week-3-lecture-notes
    # or
    git checkout -b fix/project-evaluation-criteria
    ```
2.  **Make Your Changes:**
    Edit the necessary files, add new code snippets, or update the Markdown documents following our format standards.
3.  **Commit Your Changes:**
    Write clear and concise commit messages explaining *what* was changed and *why*.
    ```bash
    git commit -m "Updated Week 1 Jupyter notebook and added weekly quiz"
    ```
4.  **Push and Open a Pull Request (PR):**
    Push your branch to GitHub and open a PR against the `main` branch.
    ```bash
    git push origin update/week-1-lecture-notes
    ```
5.  **Review and Approval:**
    Assign the designated **Course Reviewer(s)** to your PR. The reviewer will evaluate the changes.
    * If changes are needed, they will leave comments for you to address.
    * Once approved, the reviewer (or you, upon approval) will merge the branch into `main`.
```
