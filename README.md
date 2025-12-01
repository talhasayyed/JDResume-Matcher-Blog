## 🚀 What is ResumeSync AI?

**ResumeSync AI** is a smart resume analyzer that compares your resume with job descriptions using AI. It gives you:

- ✅ **Match Score** (0-10)
    
- ✅ **Improvement Suggestions**
    
- ✅ **Custom Cover Letter**
    
- ✅ **Structured JSON Output**
    

Built with **Google ADK** and **Gemini AI** using multi-agent architecture.

## ⚡ Quick Start (5 Minutes)
or you can kaggle notebook


### 1. **Setup Environment**

```Python
# Install required packages
!pip install google-adk google-genai

# Import libraries
from google.adk.agents import Agent, ParallelAgent
from google.adk.tools import AgentTool
from google.adk.runners import InMemoryRunner
```

### 2. **Copy-Paste Core Code**

```Python
# Define your agents
jd_score_agent = Agent(
    name="ScoreCalculator",
    model="gemini-2.5-flash-lite",
    instruction="Compare resume and JD. Output ONLY match score 0-10.",
    output_key="match_score"
)

resume_bullet_agent = Agent(
    name="BulletSuggester", 
    model="gemini-2.5-flash-lite",
    instruction="Suggest specific resume improvements. Bullet points only.",
    output_key="resume_bullets"
)

cover_letter_agent = Agent(
    name="CoverLetterAgent",
    model="gemini-2.5-flash-lite", 
    instruction="Generate professional custom cover letter.",
    output_key="custom_cover_letter"
)

job_info_agent = Agent(
    name="JobInfoAgent",
    model="gemini-2.5-flash-lite",
    instruction="Extract job_title and company. Output JSON only.",
    output_key="job_info"
)
```

### 3. **Create Parallel Team**

```Python
parallel_team = ParallelAgent(
    name="AnalysisTeam",
    sub_agents=[jd_score_agent, resume_bullet_agent, cover_letter_agent, job_info_agent]
)

root_agent = Agent(
    name="ResumeAnalyzer",
    model="gemini-2.5-flash-lite",
    instruction="Use AnalysisTeam tool and compile JSON output.",
    tools=[AgentTool(parallel_team)]
)
```

### 4. **Run Analysis**
```Python
# Initialize runner
runner = InMemoryRunner(agent=root_agent, app_name="ResumeSyncApp")

# Your data
resume_text = "Your resume content here..."
job_description = "Job description text here..."

# Run analysis
prompt = f"""
Analyze this resume against the job description:

RESUME:
{resume_text}

JOB DESCRIPTION:
{job_description}
"""

result = await runner.run_debug(prompt)
print(result.final_output)
```

### Output formatter into json
```Python
# After running the agent
# response = await runner.run_debug(root_prompt)

import json

# show formatted response and write in dictionary
def response_formatter(response, formatted_data_list):
    
    # Extract the final output from the response
    if hasattr(response, 'final_output') and response.final_output:
        print("Final Result:", response.final_output)
    else:
        # If final_output is empty, let's extract from the state delta
        for event in response:
            if hasattr(event, 'actions') and event.actions and event.actions.state_delta:
                state_delta = event.actions.state_delta
                
                # Check if we have the compiled JSON in the state
                if any(key in state_delta for key in ['job_title', 'company', 'match_score', 'resume_bullets', 'custom_cover_letter']):
                    # Extract individual components
                    compiled_result = {}
                    job_info_str = dict(state_delta).get('job_info').replace("```json", "").replace("```", "").strip()
                    job_info = json.loads(job_info_str)
                    compiled_result['job_title'] = job_info.get('job_title', 'Not found')
                    compiled_result['company'] = job_info.get('company', 'Not found')
                    compiled_result['match_score'] = state_delta.get('match_score', 'Not found')
                    compiled_result['resume_bullets'] = state_delta.get('resume_bullets', 'Not found')
                    compiled_result['custom_cover_letter'] = state_delta.get('custom_cover_letter', 'Not found')
                    
                    print("Compiled JSON Result:")
                    print('-'*30)
                    print(json.dumps(compiled_result, indent=2))
                    print('-'*30)
                    formatted_data_list.append(compiled_result)
                else:
                    print('-'*30)
                    # Extract from individual agent outputs
                    print("Individual Agent Outputs:")
                    print(f"Match Score: {state_delta.get('match_score', 'Not found')}")
                    print(f"Job Info: {state_delta.get('job_info', 'Not found')}")
                    print(f"Resume Bullets: {state_delta.get('resume_bullets', 'Not found')}")
                    print(f"Cover Letter: {state_delta.get('custom_cover_letter', 'Not found')}")
                    print('-'*30)
                print('\n\n')
    return formatted_data_list
print("response_formatter created")
```


### how to use
```Python
# Your existing prompt
root_prompt = f"""Analyze this Resume and JD to give insights:

Resume
---
{cv_content}
---

Job Description
---
{JD_list[0]}
---
"""
# prompt for single response
response = await runner.run_debug(root_prompt)
testdata = response_formatter(response, [])
```

Output:
```bash
Compiled JSON Result:
------------------------------
{
  "job_title": "Python Software Engineer - Backend Focus",
  "company": "Not specified",
  "match_score": "\"9\"",
  "resume_bullets": "Here are 3-4 specific bullet points to add to your resume, focusing on missing skills and experiences from the Job Description:\n\n*   Leveraged **Django** for backend development, contributing to the implementation of [mention a specific feature or module developed with Django, if possible].\n*   Optimized **PostgreSQL** database queries and schema design for high-volume data processing, resulting in [quantify improvement, e.g., a 20% reduction in query times for critical reports].\n*   Developed and deployed **microservices architecture** using Python, demonstrating experience in building and managing distributed systems.\n*   Gained practical experience with **AWS** services, including [mention specific services like EC2, S3, RDS, etc., if applicable] for deploying and managing backend applications.",
  "custom_cover_letter": "[Your Name]\n[Your Address]\n[Your Phone Number]\n[Your Email]\n\n[Date]\n\nHiring Manager\n[Company Name]\n[Company Address]\n\n**Subject: Application for Python Software Engineer - Backend Focus**\n\nDear Hiring Manager,\n\nI am writing to express my strong interest in the Python Software Engineer position, as advertised. With over three years of experience in developing scalable backend systems, building efficient APIs, and automating complex workflows, I am confident that my skills and passion align perfectly with the requirements of this role.\n\nMy background includes extensive work with Python, with a particular focus on frameworks like **Flask** and **FastAPI**, which I have used to develop robust backend services and microservices. At TechNova Systems, I successfully enhanced API response times by approximately 30% and developed internal automation tools that reduced processing time by 40%. I am adept at designing and implementing **RESTful APIs**, working with databases such as **PostgreSQL**, and have hands-on experience with **Docker** for containerization and deployment.\n\nThe job description highlights the need for experience with **PostgreSQL** for optimizing database performance and building **microservices architecture**, areas where I have practical experience. My project \"FastAPI Microservice for User Analytics\" demonstrates my ability to build efficient microservices and deploy them effectively. Furthermore, my experience with **CI/CD pipelines** using GitHub Actions and working with tools like **Celery** and **Redis** directly addresses the bonus points mentioned, enabling me to contribute to your high-volume data processing and real-time analytics needs.\n\nI am particularly excited about the opportunity to solve complex distributed systems problems in a fast-growing tech environment. My proactive approach to developing clean, maintainable, and efficient code, coupled with my commitment to writing comprehensive unit tests using **pytest**, ensures reliable and scalable solutions.\n\nThank you for considering my application. I have attached my resume for your review and welcome the opportunity to discuss how my qualifications can benefit your team.\n\nSincerely,\nAarav Kapoor"
}
------------------------------
```

## 📊 Sample Output
```Python
{
  "job_title": "Python Software Engineer",
  "company": "TechNova Systems",
  "match_score": "8",
  "resume_bullets": "• Developed microservices using Python/Flask...",
  "custom_cover_letter": "Dear Hiring Manager..."
}
```

## for multiple Job Description you can run as
```Python
result_list = []
for jd in JD_list:
    root_prompt = f"""Analyze this Resume and JD to give insights:
    
    Resume
    ---
    {cv_content}
    ---
    
    Job Description
    ---
    {jd}
    ---
    """
    # prompt for single response
    response = await runner.run_debug(root_prompt)
    result = response_formatter(response, result_list)

```

---

## 🎯 Use Cases

### For Job Seekers

- **Optimize applications** in 2 minutes
    
- **Identify skill gaps** instantly
    
- **Generate tailored cover letters** automatically
    

### For Developers

- **Multi-agent AI patterns** to learn from
    
- **Google ADK implementation** reference
    
- **Structured AI output** examples
    

### For Recruiters

- **Quick candidate screening**
    
- **Standardized evaluation**
    
- **ATS-friendly data format**
    

---

## 🔧 Customization Options

### Add More Agents

```Python
salary_agent = Agent(
    name="SalaryAnalyzer",
    model="gemini-2.5-flash-lite", 
    instruction="Analyze salary expectations based on role and experience.",
    output_key="salary_analysis"
)
```

### Modify Output Format
```Python
# Change JSON structure in root agent instruction
instruction="Compile results with: job_title, company, score, improvements, cover_letter, salary_analysis"
```

# Documentation

# Resume-JD Compatibility Analyzer: AI-Powered Career Matching System
### Abstract
The Resume-JD Compatibility Analyzer is an advanced GenAI-powered agentic workflow that revolutionizes job application processes by providing intelligent, automated analysis of resume-to-job-description compatibility. Leveraging Google's Agent Development Kit (ADK) and Gemini AI models, this system delivers comprehensive insights including match scoring, personalized improvement suggestions, and custom cover letter generation through a sophisticated multi-agent architecture.

### Objectives
Automated Compatibility Analysis: Provide instant, accurate resume-JD matching scores

Personalized Cover Letter Generation: Create tailored cover letters based on specific job requirements

Demonstrate Advanced GenAI Capabilities: Showcase multi-agent orchestration using Google ADK

Provide Actionable Insights: Offer specific, implementable resume improvement suggestions

Structured Data Output: Deliver consistent, machine-readable JSON format for integration

Reusable Template: Create scalable architecture for career service platforms

### Heigh-level Overview
```mermaid
graph TB
    A[User Input] --> B[Resume Analyzer Root Agent]
    B --> C[Parallel Agent Team]
    
    C --> D[Job Info Extractor]
    C --> E[Match Score Calculator]
    C --> F[Resume Bullet Suggester]
    C --> G[Cover Letter Generator]
    
    D --> H[Job Title & Company]
    E --> I[Compatibility Score 0-10]
    F --> J[Personalized Improvements]
    G --> K[Custom Cover Letter]
    
    H --> L[Result Compilation]
    I --> L
    J --> L
    K --> L
    
    L --> M[Structured JSON Output]
    M --> N[User Insights Dashboard]
    
    style B fill:#e1f5fe
    style C fill:#f3e5f5
    style M fill:#c8e6c9
```

### Technical Stack
Core Technologies
Google Agent Development Kit (ADK): Agent orchestration and workflow management

Gemini 2.5 Flash Lite: Multi-modal AI model for analysis and generation

Python 3.11: Backend implementation language

Jupyter/Kaggle Notebooks: Development and deployment environment

### Agent Framework

```mermaid
graph LR
    A[Google ADK] --> B[Agent Base Class]
    B --> C[Parallel Agent]
    B --> D[Sequential Agent]
    B --> E[Tool Agent]
    
    C --> F[Concurrent Execution]
    D --> G[Step-by-Step Flow]
    E --> H[Function Tools]
    
    F --> I[State Management]
    G --> I
    H --> I
```

### Problem Statement
Current Challenges in Job Applications
Time-Consuming Manual Analysis: Candidates spend hours analyzing JD compatibility

Inconsistent Evaluation: Subjective resume screening leads to biased outcomes

Generic Applications: One-size-fits-all approach reduces success rates

Missing Optimization: Lack of specific, actionable improvement suggestions

Integration Complexity: Disconnected tools for resume analysis and cover letter generation

Market Gap
The recruitment industry lacks intelligent, integrated systems that provide:

Real-time compatibility scoring

Personalized improvement recommendations

Automated custom document generation

Structured data output for ATS integration

### Solution Architecture
Multi-Agent Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant R as Root Agent
    participant P as Parallel Team
    participant J as Job Info Agent
    participant S as Score Agent
    participant B as Bullet Agent
    participant C as Cover Letter Agent
    
    U->>R: Submit Resume + JD
    R->>P: Orchestrate Parallel Analysis
    P->>J: Extract Job Metadata
    P->>S: Calculate Match Score
    P->>B: Generate Improvements
    P->>C: Create Cover Letter
    
    J-->>P: Job Title & Company
    S-->>P: Compatibility Score
    B-->>P: Resume Suggestions
    C-->>P: Custom Cover Letter
    
    P-->>R: Aggregated Results
    R-->>U: Structured JSON Response
```

Agent Specialization
1. Root Coordinator Agent
    * Purpose: Workflow orchestration and result compilation
    * Input: Resume text + Job Description
    * Output: Structured JSON with all insights
    * Tools: Parallel agent team integration

2. Job Info Extractor Agent
    * Purpose: Metadata extraction from job descriptions
    * Output: {"job_title": "...", "company": "..."}
    * Significance: Enables personalized addressing and tracking
3. Match Score Calculator Agent
    * Purpose: Quantitative compatibility assessment
    * Scale: 0-10 scoring system
    * Factors: Skills match, experience alignment, keyword optimization

4. Resume Bullet Suggester Agent
    * Purpose: Actionable improvement recommendations
    * Output: Specific, implementable bullet points
    * Focus: Gap analysis and skill highlighting

5. Cover Letter Generator Agent
    * Purpose: Personalized application document creation
    * Customization: JD-specific content and requirements addressing
    * Format: Professional business letter structure

### Integration Capabilities
API Integration Points

```mermaid
graph TB
    A[Job Portal APIs] --> B[JD Fetching Module]
    C[Resume Parsing Services] --> D[Resume Processing]
    B --> E[Compatibility Analyzer]
    D --> E
    E --> F[Results Database]
    F --> G[User Dashboard]
    F --> H[ATS Integration]
    F --> I[Analytics Platform]
    
    style E fill:#fff3e0
```

### Business Applications
For Job Seekers
Application Optimization: Higher response rates from employers

Time Efficiency: 80% reduction in manual analysis time

Career Guidance: Data-driven skill development insights

Confidence Building: Quantitative validation of qualifications

For Employers & Recruiters
Screening Efficiency: Automated preliminary candidate assessment

Quality Improvement: Better-matched applicant submissions

Data Analytics: Recruitment process insights and optimization

Candidate Experience: Enhanced application journey

For Educational Institutions
Career Services: Enhanced student placement support

Curriculum Development: Industry requirement alignment

Alumni Services: Continuous career development support

### Capstone Significance
This project demonstrates mastery in:

Advanced AI Agent Development: Multi-agent system design and orchestration

Google Cloud AI Integration: Enterprise-grade AI service utilization

Real-World Problem Solving: Practical application of GenAI technology

Scalable Architecture: Production-ready system design

API-First Development: Integration-friendly output formatting

