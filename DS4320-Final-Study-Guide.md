# DS 4320: Data by Design — Final Exam Study Guide
> **Exam:** Thursday, April 30, 14:00–17:00 (180 min) | In-class only | Paragraph-format answers  
> **Coverage:** All topics below + all midterm definitions (open season) | ~50% from question bank  
> **Format:** Topic Sheet → paragraph answers (not bullet lists like midterm)

---

## HOW TO USE THIS GUIDE
- The **Question Bank** (13 Qs) is starred ⭐ — write a full paragraph for each of those.
- The **Midterm Definitions** are reproduced with their *telos* — know the concept behind each.
- Everything else is exam-eligible; understand the *why*, not just the definition.

---

# PART I: QUESTION BANK — WRITE THESE OUT ⭐

> 50% of the final will come from these 13 questions. Practice writing full paragraph answers.

---

### Q1 ⭐ When sharing a dataset, why is it essential to share the metadata as well?

Metadata provides the **context** required to correctly interpret, trust, and reuse a dataset. Without it, another user cannot know what each variable means, how values were collected and processed, what units or formats apply, what time/location coverage exists, what coding schemes were used (including missing-value conventions), what quality limitations exist, or what licensing or privacy constraints apply. Data without metadata is essentially meaningless strings and numbers — it cannot be reproduced, validated, or reused responsibly. As Professor Alonzi put it: metadata is "data that describes other data for the purpose of contextualizing." Sharing data without metadata is like handing someone a book with no title, author, or chapter labels.

---

### Q2 ⭐ When working in the relational model, why is it important to normalize your data?

Normalization uses **Normal Forms** — a set of rules for structuring tables to reduce redundancy and preserve data integrity. Un-normalized data leads to **update anomalies** (changing one fact requires changing it in many places), **insertion anomalies** (you can't add partial information), and **deletion anomalies** (deleting one row accidentally destroys other facts). By eliminating duplicate data and ensuring every attribute depends on its primary key, normalization makes the database easier to maintain, query, and trust. It also relates directly to the **many-to-many problem**: M2M relationships in an un-normalized schema cause data duplication and make integrity hard to maintain, which is why junction/bridge tables are used to decompose them into two one-to-many relationships.

---

### Q3 ⭐ Why are biases introduced at data collection difficult or impossible to mitigate?

Biases introduced at collection are problematic because **the information that was never recorded cannot be recovered**. If certain groups were excluded from sampling, if questions were phrased in a leading way, or if the measurement instrument itself favored certain outcomes, those distortions are baked into the data permanently. Post-hoc statistical corrections (like sampling weights) can partially adjust for *known* biases, but they require knowing what was missed — which is often impossible. Collection bias is also self-reinforcing: survivorship bias means subjects who dropped out have weight zero, so their data is simply absent. As the NHANES homework illustrated, unweighted analysis treats the dataset as if bombers that didn't return simply didn't exist. You can mitigate *epistemic* bias (what you could know but don't) through blinding and careful study design, but once collection is complete, **aleatoric uncertainty cannot be removed after the fact**.

---

### Q4 ⭐ Why is the process of setting goals, collecting data, and analyzing data iterative?

The process is iterative because each step generates new information that changes what you know and what you need. When you analyze data, you may find that your goal was too vague to be measured, leading you to redefine it. When you collect data, you may discover that your sampling strategy introduces biases you hadn't anticipated, requiring redesign. The Double Diamond process (Discover → Define → Develop → Deliver) acknowledges this: the Define step often sends you back to Discovery. Similarly, after analysis you may find your initial Figure of Merit was not a good proxy for the real goal, requiring you to re-specify it and collect more data. Real-world data science follows the **Scientific Research Flowchart**: standing on the shoulders of giants, collecting new data, and reaching the "Eureka" moment — but that moment often reveals the next question, restarting the cycle.

---

### Q5 ⭐ Why is a data dictionary valuable?

A data dictionary documents **what each feature means** — the name, type, units, allowed values, and description of every column in a dataset. Without it, even people on the same team may interpret variable names differently (e.g., does "age" mean age at enrollment or age at last visit?). It enables: (1) correct analysis by anyone who uses the data, (2) reproducibility — another researcher can replicate your work exactly, (3) error detection — encoding rules make it obvious when values are out of range or misformatted, and (4) collaboration across disciplines, since domain-specific coding schemes (like NHANES variable codes) are otherwise opaque. A data dictionary is a core piece of **metadata** and a prerequisite for a dataset to meet the **FAIR** principles (Findable, Accessible, Interoperable, Reusable).

---

### Q6 ⭐ Why do the same statistical concepts appear in different domains in different forms?

This is the concept of **Domain Localization** — the representation of a general principle in a specific domain. Statistics is a universal toolkit, and each field re-derives and re-names its tools to match the vocabulary and needs of its practitioners. For example, "standard error" in statistics is "measurement uncertainty" in physics, "margin of error" in polling, and "confidence interval half-width" in medicine — all the same mathematical object. A **Figure of Merit** is a domain-localized scalar used to assess performance; its form (e.g., signal-to-noise ratio in engineering, p-value in science, F1-score in ML) changes by domain, but the underlying idea is the same. Understanding this prevents data scientists from re-inventing the wheel and helps them communicate across disciplines.

---

### Q7 ⭐ Why is a project doomed to fail if you do not define a specific goal?

Without a specific, measurable goal, there is no way to know when you have succeeded, which data to collect, or what counts as a good solution. Vague goals like "improve transportation" or "reduce inconvenience" cannot be measured, tested, or handed off to an engineer. The **Double Diamond** process and the **Press Release** technique both exist precisely to force specificity at the Define step. A **goal** is defined in this class as a "measurable, quantified objective." If the goal is not specific, the problem statement cannot guide data collection (you won't know what to measure), the analysis cannot evaluate success (you have no benchmark), and different stakeholders will interpret the outcome differently — making agreement impossible. This is why Prof. Alonzi says: "The more precise your definitions, the more specific your problem statement, the better your solutions will be."

---

### Q8 ⭐ Why would a data scientist choose the document model over the relational model?

A data scientist would choose the **document model** (e.g., MongoDB, JSON-based stores) when: (1) the data has a **flexible or evolving schema** — documents can have different fields without requiring schema migrations; (2) the data is naturally **hierarchical or nested** — a document can embed sub-documents rather than splitting across multiple joined tables; (3) **reads dominate writes** and the application often needs a whole "object" at once (e.g., a user profile with all its attributes); (4) the domain has high schema variability across records (e.g., product catalogs where different product types have different attributes). The document model avoids the **Object-Relational Impedance Mismatch (ORIM)** — the friction that arises when object-oriented code must be mapped to flat relational tables. It uses an **implicit schema** (enforced by the application) rather than a declared one.

---

### Q9 ⭐ Why would a data scientist choose the relational model over the document model?

A data scientist would choose the **relational model** when: (1) **data integrity** is paramount — foreign keys and constraints prevent orphaned records and enforce consistency; (2) the data has many **relationships** between entities that need to be queried flexibly (e.g., any book by any author); (3) **normalization** is needed to reduce redundancy and enforce a single source of truth; (4) **complex queries** across multiple entities benefit from relational algebra (JOINs, aggregations); (5) the schema is **stable and well-understood** upfront. The relational model enforces an **explicit schema**, which provides guardrails. It is best suited for transactional systems (banking, inventory, medical records) where correctness and consistency take priority over flexibility.

---

### Q10 ⭐ Why is it important to include a license with your dataset?

A **license** defines the rights and conditions under which data can be used, modified, redistributed, and cited. Without a license, the default legal position in most jurisdictions is **all rights reserved** — meaning users technically cannot legally reuse the data even if it is publicly posted. Including a license removes ambiguity: it tells users what they can do (commercial use, modification, redistribution) and what they must do (attribute the source, share-alike). This is essential for FAIR data (Reusable). It also protects the creator by establishing terms. For data containing human subjects, a license can specify privacy constraints and permitted uses, reducing the risk of misuse. A dataset without a license is not truly "open" data, even if it is freely downloadable.

---

### Q11 ⭐ When designing a relational database, why is it best practice to avoid many-to-many relationships?

Many-to-many (M2M) relationships cannot be directly represented in a relational table without creating **data duplication**. If you try to put both sides of an M2M relationship in a single table (e.g., books and authors), you must repeat either the book record for each author, or the author record for each book — creating **redundancy** that causes update, insertion, and deletion anomalies. The standard solution is a **junction/bridge table** (e.g., a `BookAuthor` table with foreign keys to both `Book` and `Author`), which decomposes the M2M relationship into two one-to-many relationships. This preserves **referential integrity**, eliminates redundancy, and makes queries easier to write and maintain. The **many-to-many problem** is a central motivation for normalization in relational design.

---

### Q12 ⭐ Why is it so challenging to convey meaning through data?

Conveying meaning through data is difficult because data represents the world through **abstraction** — symbols and numbers that require shared context to interpret. This relates to the **Shannon-Weaver model of communication**: even if the bits are transmitted perfectly (the **technical problem**), whether those symbols achieve their intended effect is the **effectiveness problem**, and it is far harder. Meaning is lost when: the data dictionary is absent (nobody knows what "1" means in a column), when domain localization creates different vocabularies for the same concept, when **context** (the information necessary for proper interpretation) is missing, when visualizations are misleading or incomplete, or when the recipient has different assumptions than the creator. Data requires metadata, provenance, uncertainty quantification, and narrative explanation to fully convey meaning across contexts and disciplines.

---

### Q13 ⭐ Some say "synthetic data isn't real data." Why are they wrong?

Synthetic data is generated algorithmically to mimic the statistical properties of real data, but it is **real data in every meaningful sense** — it has a schema, values, statistical distributions, and can be used for analysis, model training, and hypothesis testing. Critics conflate "real data" with "data collected by direct observation," but this is too narrow. The value of data lies in the information it encodes, not in its source. Synthetic data is particularly valuable when: (1) real data is scarce or expensive to collect, (2) privacy constraints prevent sharing real data (e.g., medical records), (3) you need to simulate edge cases or rare events. The process of creating synthetic data requires deep understanding of the domain — which is itself a form of knowledge codification. As long as synthetic data is **documented with provenance** (you know it is synthetic and how it was generated), it meets the standards of **Established Data** just as observational data does.

---

# PART II: TOPIC SHEET — FULL COVERAGE

---

## 1. Problem Definition (Weeks 1, 9, 10)

**What is it?** The process of translating a vague real-world concern into a precise, measurable statement.

**Why it matters:** Vague problems cannot be solved. The Define step of the Double Diamond forces you to specify *exactly* what is wrong, for *whom*, under what conditions.

**Key techniques:**
- **Double Diamond:** Discover → Define → Develop → Deliver. The key insight is that you diverge (discover many possible problems), then converge (define the specific one).
- **Press Release (Working Backwards):** Write the press release for your solution before building it. Forces you to articulate the human benefit and the specific goal upfront.
- **Specificity test:** Replace vague language. "Inconvenient" → how many minutes of delay? "Not enough" → what is the minimum threshold? "Too short" → define the cutoff.

**Example from class:** "It is inconvenient for students with back-to-back classes in the DS building and Nau Hall" → needs to be quantified: how many students? what days? how many minutes between classes? what percentage miss the start?

---

## 2. Goal Setting (Weeks 1, 9, 10)

**Definition (from midterm sheet):** A **goal** is a measurable, quantified objective.

**Key principle:** If you can't measure it, it's not a goal — it's a wish.

**Why iterative:** Goals are often refined after data collection reveals that the original goal was unmeasurable or measured the wrong thing.

**Connection to Figure of Merit:** The Figure of Merit (FoM) is the scalar that operationalizes your goal. Choosing the wrong FoM means optimizing for the wrong thing.

**GDA Constraint Triangle (Weeks 9–10):**  
The three vertices represent **Goal**, **Data**, and **Analysis**. Each constrains the others:
- You can't pursue a goal your data doesn't support.
- You can't run an analysis your data isn't structured for.
- You can't set a goal that can't be analyzed.
Iteration happens because adjusting one vertex requires adjusting the others.

---

## 3. Synthetic Data (Week 2)

**What it is:** Data generated algorithmically (by simulation, statistical models, or generative AI) to mimic real-world distributions.

**Why it's valuable:**
- Privacy preservation (no real individuals' data exposed)
- Augmenting scarce real data
- Testing edge cases and rare events
- Reproducible benchmarks (fixed seed → same data every time)

**The debate (see Q13):** "It's not real data" — wrong, because data's value is in its information content, not its origin. As long as provenance is documented, synthetic data is fully legitimate.

**Connection to RNG/Seed:** Synthetic data generation relies on **random number generators**. A **seed** makes the sequence reproducible. Common algorithms: **PCG64** and **Mersenne Twister**.

---

## 4. Domain Localization (Week 2)

**Definition (midterm sheet):** The representation of a general principle in a specific domain (e.g., medicine, physics).

**Why it matters:** The same statistical concept appears under different names in different fields. A data scientist must recognize these equivalences to communicate across disciplines and avoid reinventing the wheel.

**Examples:**
| General Concept | Physics | Medicine | ML | Polling |
|---|---|---|---|---|
| Figure of Merit | Signal-to-noise | Sensitivity/Specificity | F1 Score | Margin of Error |
| Uncertainty | Measurement error | Confidence interval | Validation loss | Standard error |
| Sampling weight | N/A | Study weight | Class weight | Demographic weight |

---

## 5. Communication Theory (Week 2)

**Shannon-Weaver Model:** The classic model of communication with three problems:
1. **Technical Problem:** Can the bits be transmitted accurately? (Solved by engineering)
2. **Semantic Problem:** Do the symbols carry the right meaning?
3. **Effectiveness Problem (most important for DS):** Did the symbols achieve their intended effect on the recipient?

**Relevance to data science:** Data is a communication medium. Transmitting a dataset without metadata, documentation, or context solves only the technical problem — the meaning may still be lost. This is why metadata, data dictionaries, provenance, and licensing all exist.

**Connection to Q12:** Conveying meaning through data is hard because the effectiveness problem is unsolved.

---

## 6. What is Data / Dataset (Week 2)

- **Data:** Recorded symbols representing observations, measurements, or facts about the world.
- **Dataset:** A structured collection of data, organized according to a schema, intended for analysis.
- **Established Data (UVADS-specific term):** Data that meets the standards taught in this class — has a data dictionary, provenance, uncertainty quantification, license, and is FAIR-compliant.

**Key distinctions:**
- Data ≠ Information ≠ Knowledge (see next section)
- Raw data ≠ Established Data

---

## 7. What is Information / Knowledge (Week 2)

- **Data:** Raw recorded values (numbers, strings).
- **Information:** Data in context — when you know *what* the values mean.
- **Knowledge:** Information internalized and connected to other understanding — the ability to act on information appropriately.

**Progression:** Data → (add context/metadata) → Information → (add understanding/synthesis) → Knowledge

**Why this matters for DS:** A data scientist's job is not just to collect data but to transform it into information (via metadata and dictionaries) and ultimately into actionable knowledge (via analysis and communication).

---

## 8. Data Collection / Creation (Week 3)

**Types of collection:**
- **Observational:** Record what exists without intervention (surveys, sensors).
- **Experimental:** Intervene and measure the effect (**RCT** = Randomized Controlled Trial).
- **Synthetic:** Generate algorithmically.

**Key concepts:**
- **Selection vs. Sampling:** *Selection* is the process of choosing what to include; *sampling* is the specific method used.
- **Sampling Weight:** A factor used to scale samples back to the full population. Used when certain groups are over- or under-represented in the sample.
- **Stratified Sampling:** Divide the population into strata (subgroups) and sample from each separately.
- **Oversampling:** Intentionally sampling a group at a rate higher than their base rate (e.g., to ensure rare groups are represented).
- **Representative Sample:** A sample whose distribution matches the target population distribution.

---

## 9. Collection Bias (Week 3)

**Key principle from class:** *"When someone says 'bias,' watch your wallet."* — Prof. Alonzi. The term is used loosely; be precise about what kind of bias.

**Types:**
| Bias Type | Definition |
|---|---|
| **Selection Bias** | Systematic error in who/what gets included |
| **Survivorship Bias** | A type of selection bias; caused by subjects not completing the study period (their weight = 0) |
| **Sampling Bias** | Distortion from how the sample was drawn |
| **Cognitive Bias** | Errors in human judgment during data interpretation |

**Why collection bias is hard to mitigate (see Q3):** Once the data is collected, the missing observations are gone. You can't retroactively add the bombers that didn't return. Post-hoc weights can adjust for *known* imbalances but can't recover missing information.

**Mitigation strategies:**
- **Blind Analysis:** Withhold information from the analyzer to prevent unconscious bias.
- **RCT:** Random assignment prevents selection bias in experiments.
- **Sampling weights:** Adjust for known under/over-representation.
- **Oversampling** of under-represented groups.

**NHANES example from HW:** Real survey uses weighted sampling. Treating unweighted analysis as the "truth" is like ignoring bombers that didn't return — a classic survivorship bias.

---

## 10. Relational Model & Normal Forms (Week 4)

**The Relational Model:**
- Organizes data into **tables** (relations) with **rows** (records) and **columns** (attributes).
- Relationships between tables are enforced through **primary keys** and **foreign keys**.
- Queries are expressed using **relational algebra** (SELECT, PROJECT, JOIN, etc.) or **SQL**.

**Key Vocabulary:**
- **Entity:** The real-world object being modeled (e.g., a Book, a Student).
- **Attribute:** A property of an entity (e.g., title, ISBN, enrollment_date).
- **Record:** One row; one instance of an entity with values for each attribute.
- **Schema:** The definition of tables, columns, types, and relationships.
- **ERD (Entity-Relationship Diagram):** A diagram showing entities, attributes, and their relationships, including cardinality.
- **Cardinality:** How many of one entity relate to how many of another (one-to-one, one-to-many, many-to-many).
- **Primary Key (PK):** A unique identifier for each record in a table.
- **Foreign Key (FK):** A primary key from a different table, used to create relationships.
- **Junction/Bridge Table:** Used to decompose many-to-many relationships into two one-to-many relationships.

**Normal Forms:** Rules for structuring tables to reduce redundancy and preserve integrity.  
*You don't need to name 1NF/2NF/3NF specifically, but understand what normalization achieves.*

**The Many-to-Many Problem (see Q11):**  
Book ↔ Author is M2M. Direct encoding causes duplication. Solution: `Book`, `Author`, `BookAuthor` (junction table with FKs to both).

**Board Problem from class:**
- 1 book, 2 authors → `BookAuthor` has 2 rows; without junction table, must duplicate entire book record.
- Adding another book with 3 authors → `BookAuthor` gets 3 more rows; much cleaner than duplication.

---

## 11. Schema — Explicit and Implicit (Weeks 4, 9–14)

- **Explicit Schema:** Declared upfront in the database definition (DDL). The RDBMS enforces it. Used in the relational model.
- **Implicit Schema:** Enforced by the application, not the database engine. Records *can* have different structures. Used in the document model (NoSQL).

**Why it matters:**
- Explicit schema → strong guarantees, less flexible, changes require migrations.
- Implicit schema → flexible, easier to iterate, but application must enforce consistency.

**ORIM (Object-Relational Impedance Mismatch, Week 13):**  
The friction between object-oriented code (which uses objects, inheritance, and nested structures) and the relational model (which uses flat tables and joins). The document model reduces ORIM by storing data in a format closer to how application code represents it (JSON/BSON ≈ Python dict/JavaScript object).

---

## 12. Data Models (Weeks 4, 9–15)

**The two models you need to know for direct questions:**

| Feature | Relational Model | Document Model |
|---|---|---|
| Structure | Tables with rows and columns | Documents (JSON/BSON) with nested fields |
| Schema | Explicit (declared) | Implicit (application-enforced) |
| Relationships | Foreign keys and joins | Embedding or reference |
| Strength | Integrity, complex queries, normalization | Flexibility, nested data, low ORIM |
| Weakness | ORIM, schema rigidity | No built-in referential integrity |
| Use when | Stable schema, many relationships | Evolving schema, hierarchical data |
| Example systems | PostgreSQL, MySQL | MongoDB, CouchDB |

**Also know (general):**
- **Abstraction Levels:** View → Conceptual → Logical → Physical. Each layer hides complexity from the layer above.
- **SQL vs. NoSQL:** SQL is a *language* (not a database). NoSQL describes a *category* of data models that are not relational.
- **SQL vs. MySQL:** MySQL is a specific RDBMS (system); SQL is the language used to query it.

---

## 13. Data Dictionary (Week 5)

**Definition (midterm):** Documentation of what each feature means.

**What it contains:**
- Column name
- Data type
- Units of measurement
- Allowed values / range
- Description of what the variable represents
- How missing values are coded

**Why valuable (see Q5):** Enables correct interpretation, reproducibility, error detection, and cross-disciplinary collaboration. A core metadata artifact required for FAIR compliance.

---

## 14. Metadata (Weeks 5–6)

**Definition (midterm):** Data that describes other data for the purpose of contextualizing.

**Types:**
- **Internal/Embedded Metadata:** Encoded with the data itself (e.g., EXIF data in a JPEG, column headers in a CSV).
- **External Metadata:** Exists in a separate location (e.g., a separate README or data dictionary file).

**The six types from class (Weeks 5–6):**
1. **Data Dictionary** — what each variable means
2. **Statement of Uncertainty Quantification** — how uncertain are the measurements
3. **Provenance** — context of creation and history
4. **Data Management Plan (DMP)** — how the dataset will be handled over its full lifecycle
5. **License** — rights and conditions of use
6. **Ethical Statement** — potential harms, consent, privacy considerations

**Provenance vs. DMP:**
- **Provenance:** Context of creation and history of a dataset (where did it come from? how was it transformed?).
- **DMP:** Addresses the handling of the dataset over its *whole lifecycle* (storage, sharing, archiving, deletion).

**Why essential (see Q1):** Without metadata, data cannot be correctly interpreted, trusted, or reused.

---

## 15. FAIR vs. CARE (Week 6)

| | FAIR | CARE |
|---|---|---|
| **Stands for** | Findable, Accessible, Interoperable, Reusable | Collective benefit, Authority, Responsibility, Ethics |
| **Focus** | Technical (machine-readable, discoverable) | Human impact (especially Indigenous data sovereignty) |
| **Who benefits** | Researchers, machines, systems | Communities, especially marginalized ones |
| **Telos** | FAIR has a technical focus; CARE has a focus on human impact (machine focus vs. human focus) |

**Key distinction:** FAIR tells you *how* to publish data technically. CARE tells you *who should benefit* and *who has authority* over data.

---

## 16. Licenses (Week 6)

**Definition (midterm):** Rights and documentation of data use.

**Why important (see Q10):** Without a license, all rights are reserved by default — even public data technically can't be legally reused.

**What a license specifies:**
- Can you use the data commercially?
- Do you need to attribute the creator?
- Can you modify or redistribute it?
- Do derivative works need the same license (share-alike)?

**Common types:** Creative Commons (CC0, CC-BY, CC-BY-SA, etc.), Open Database License (ODbL), domain-specific licenses.

---

## 17. Replication Crisis (Week 6)

**What it is:** A widespread failure to reproduce published scientific findings when experiments are repeated. Particularly acute in psychology, medicine, and social science.

**Causes (connection to course topics):**
- **P-hacking / HARKing:** Researchers test many hypotheses and only report significant results.
- **Underpowered studies:** Too small a sample to detect real effects reliably.
- **Publication bias:** Journals favor positive results (a form of survivorship bias).
- **Poor provenance:** Original data/code not shared, so replication is impossible.
- **Implicit schema / undocumented data transformations:** Replicators can't reproduce the pipeline.

**Course connection:** This is why **FAIR data**, **data dictionaries**, **provenance**, **DMPs**, and **licenses** matter. Without them, science cannot be replicated. Sharing code and data in a GitHub repo with a proper README is a direct mitigation.

---

## 18. GDA Constraint Triangle (Weeks 9–10)

**Three vertices:** **G**oal — **D**ata — **A**nalysis

**The triangle means:** Each vertex constrains the others. You cannot pursue a goal your data can't support. You cannot run an analysis your data isn't structured for. You cannot set a goal without knowing what analysis will evaluate it.

**Why iterative:** Adjusting one vertex (e.g., changing your goal) requires revisiting the other two (does your existing data support the new goal? does the analysis change?). This drives the iterative nature described in Q4.

**Practical application:** When handed a new dataset (like SoccerMon in class), you first understand what data you *have*, then define what goal is *achievable*, then choose an analysis method. You can't start from an arbitrary goal and ignore the data.

---

## 19. GitHub / README / GFM (Week 11)

**Why GitHub for data science:**
- Version control for code and data pipelines.
- Platform for sharing datasets with provenance (commit history).
- README provides the human-readable entry point for a dataset or project.

**GFM (GitHub Flavored Markdown):**
- The variant of Markdown used on GitHub.
- Supports tables, task lists (`- [ ]`), syntax-highlighted code blocks (``` ```python ```), and callouts.
- A README.md in GFM is the standard way to document a dataset repository.

**What a good README includes:**
- Project/dataset description
- How to use/install
- Data dictionary reference
- License
- Provenance / citation
- Contact information

**File Permissions (ongoing):**
- Unix-style permissions (read/write/execute for owner/group/world).
- HW submission note: 10% penalty if you have to be asked to fix permissions.
- `chmod` to fix permissions; ensure files are readable by the grader.

---

## 20. Document DB / ObjectDB (Week 13)

**Document Model:** Stores data as documents (typically JSON or BSON), each of which can have a different structure. Related to the NoSQL category.

**When to choose (see Q8):**
- Hierarchical/nested data
- Evolving schema
- Application-centric data access (read whole object at once)
- High flexibility needed

**Key terms:**
- **Implicit Schema:** The structure is defined by the application, not the database engine.
- **NoSQL:** Not a language, but a category of data models not based on the relational model.
- **JSON:** JavaScript Object Notation — the standard format for document model data.

---

## 21. ORIM — Object-Relational Impedance Mismatch (Week 13)

**What it is:** The friction that arises when you try to map object-oriented program data structures (objects, inheritance, nesting) to relational tables (flat rows and columns).

**The mismatch:** An "Author" object in code might have a list of books, nested addresses, and methods. In a relational table, you can't store a list in a cell — you need to split it into separate tables and join them. Every read of an "Author" requires joining multiple tables.

**Why it matters:** ORIM increases development complexity, slows queries, and creates maintenance burden. It's a primary reason data scientists sometimes choose the document model over the relational model.

**Solution options:**
- Use a document DB (MongoDB) — store objects natively as JSON.
- Use an ORM (Object-Relational Mapper) — abstraction layer (but doesn't eliminate mismatch, just hides it).
- Accept ORIM when the benefits of the relational model (integrity, normalization) outweigh the cost.

---

## 22. SQL, Python, Markdown, JSON (Weeks 1–15)

**SQL (Structured Query Language):**
- A *language* for querying relational databases — NOT a database itself.
- **MySQL** is a specific RDBMS that speaks SQL. PostgreSQL is another.
- **SQL vs. NoSQL:** SQL is a language; NoSQL is a data model category.
- Core operations: SELECT, FROM, WHERE, JOIN, GROUP BY, ORDER BY.
- **Relational Algebra:** The formal theory behind SQL — select (σ), project (π), join (⋈), union, difference.

**Python:** The language of data science in this class. Used for: data loading, analysis, statistical computation, and connecting to databases.

**Markdown / GFM:** Lightweight markup language for documentation. Used in README files, Jupyter notebooks, and homework submissions. GitHub Flavored Markdown (GFM) adds tables, task lists, and callouts.

**JSON (JavaScript Object Notation):**
- The standard data format for document databases and APIs.
- Key-value pairs, nested objects, and arrays.
- Relates to the document model's implicit schema.

---

## 23. File Permissions (Weeks 1–15)

**Unix permissions:** Each file has read (r), write (w), execute (x) permissions for: owner, group, world.

**Notation:**
- `rwxr-xr--` = owner can read/write/execute; group can read/execute; world can only read.
- Octal: `755` = owner rwx, group r-x, world r-x.

**`chmod` command:** Change file permissions.  
- `chmod 644 file.csv` → owner read/write, everyone else read-only.
- `chmod 755 script.py` → owner full, others read+execute.

**Course relevance:** HW submissions require correct permissions. A 10% penalty applies if permissions must be fixed by the grader. Standard practice: data files `644`, scripts `755`.

---

# PART III: MIDTERM DEFINITIONS (ALL INCLUDED — OPEN SEASON)

> Know the **telos** (core idea) for each, and be able to use it in a paragraph answer.

| Term | Telos / Definition |
|------|-------------------|
| **Abstraction Level** | Layer of detail at which we view data: view → conceptual → logical → physical. |
| **Accuracy vs. Precision** | Accuracy = closeness to truth; precision = consistency/repeatability of measurement. |
| **Blind Analysis** | Withholding information from the analyzer to combat bias. |
| **Cardinality** | How many of one entity relate to how many of another (one-to-one, one-to-many, many-to-many). |
| **Confidence Level vs. Standard Error** | Confidence level is the value used to scale the SE to produce a confidence interval. |
| **Context** | Information necessary for proper interpretation of data. |
| **Data Dictionary** | Documentation of what each feature means. |
| **Domain Localization** | Representation of a general principle in a specific domain. |
| **Entity vs. Attribute** | Entity = real-world object being modeled; attribute = a property of an entity. |
| **Epistemic/Systematic vs. Aleatoric/Stochastic** | Epistemic = could know but don't (reducible); aleatoric = cannot know, inherent randomness (irreducible). |
| **ERD** | Entity-Relationship Diagram: shows entities, attributes, and relationships with cardinality. |
| **Error Bar** | Visual showing uncertainty around a point estimate (e.g., ±1 SE or CI). |
| **Established Data** | *UVADS-specific.* Data that meets the standards taught in this class. |
| **FAIR vs. CARE** | FAIR = technical focus (Findable, Accessible, Interoperable, Reusable); CARE = human focus (Collective benefit, Authority, Responsibility, Ethics). |
| **Figure of Merit** | A scalar, usually a ratio, used to assess performance. |
| **Goal** | A measurable, quantified objective. |
| **Human-Centered Design vs. Design Thinking** | Design thinking is a set of ideas of which HCD is a subset. |
| **Internal/Embedded vs. External Metadata** | Embedded = encoded with the data; external = in a separate location. |
| **Junction/Bridge Table** | Used to decompose many-to-many relationships into one-to-many relationships. |
| **License** | Rights and documentation of data use. |
| **Metadata** | Data that describes other data for the purpose of contextualizing. |
| **Normal Forms** | Rules for structuring tables to reduce redundancy and preserve integrity. |
| **Oversampling** | Intentionally sampling a group at a rate higher than their base rate. |
| **PCG64 and Mersenne Twister** | Algorithms that produce sequences of pseudo-random numbers. |
| **Primary Key vs. Foreign Key** | PK = unique identifier; FK = a primary key from a different table. |
| **Provenance vs. DMP** | Provenance = context of creation and history; DMP = handling of the dataset over its whole lifecycle. |
| **Query** | Action taken to retrieve information from a database. |
| **RNG (Random Number Generator)** | Algorithm that yields (pseudo-)random numbers. |
| **RCT** | Randomized Controlled Trial: treatment and control group assigned at random. |
| **Record** | One row in a table; one instance of an entity with values for each attribute. |
| **Relational Algebra** | Formal operations (select, project, join, etc.) defining how tables are combined and filtered. |
| **Representative Sample** | Sample whose distribution matches the target population distribution. |
| **Sampling Weight** | Factor used to scale samples to the full population. |
| **Schema** | Definition of tables, columns, types, and relationships. |
| **Selection Bias vs. Survivorship Bias** | Survivorship bias comes from subjects not completing the study period; it is a type of selection bias. |
| **Seed** | Initial value that fixes an RNG so the same "random" sequence can be reproduced. |
| **SQL vs. MySQL** | MySQL = a specific RDBMS; SQL = the language used to query it. |
| **SQL vs. NoSQL** | SQL is a language; NoSQL describes a category of data models not based on RDBMS. |
| **Standard Deviation vs. Standard Error** | SE = SD scaled by 1/√n. |
| **Stratified Sampling** | Dividing population into strata and sampling from each separately. |
| **Technical Problem vs. Effectiveness Problem** | Technical = can bits be transmitted? Effectiveness = did they achieve their goal? (Shannon-Weaver) |
| **The Many-to-Many Problem** | M2M relationships in the relational model create data duplication and make integrity hard to maintain. |
| **Uncertainty** | Lack of knowledge about a value (used in a general sense in this class). |

---

# PART IV: QUICK-REFERENCE — KEY QUOTES & PRINCIPLES

> These capture the spirit of the course and may guide paragraph answers.

- *"The more precise your definitions, the more specific your problem statement, the better your solutions will be."* — Prof. Alonzi
- *"When someone says 'bias,' watch your wallet."* — Prof. Alonzi (bias is overloaded; be precise)
- *"What's wrong with discomfort? Some of the best learning moments come from discomfort."* — Ruth Simmons (cited in class)
- Data Science's weekly questions: **Why does this dataset exist? Will they listen? Is there bias? How should I structure it? Where's the dictionary? Can someone you've never met use it? Can I use this dataset?**
- **Established Data** = a dataset that answers YES to all the above questions.

---

# PART V: FINAL EXAM STRATEGY

1. **Write in paragraphs.** The final uses paragraph-format answers, unlike the midterm's one-sentence definitions. Practice connecting concepts together.
2. **Use the vocabulary.** Definitions from the midterm sheet are fair game — use the precise terms.
3. **Lead with the "why."** Every question bank Q starts with "Why…" — your answer should address causation, not just description.
4. **Cross-reference topics.** E.g., Q3 (collection bias) → connects to survivorship bias, sampling weights, epistemic vs. aleatoric. Show you see the connections.
5. **50% from the bank** — memorize and practice all 13 Q bank answers.
6. **180 minutes for ~paragraph answers** — budget ~10–15 min per question.

---

*Study guide built from DS 4320 lecture slides (Weeks 1–14), midterm definitions sheet, and final exam question bank. Good luck!*
