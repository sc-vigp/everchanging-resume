# Everchanging Resume

A small project that would update any resume as per the inputs.

## Workflow

1. Get the Job Description
2. An agent works on the job description and identifies the key changes that are required in the main resume.
3. Once that is done, another agent updates the resume. 
4. First step for updating the resume is creating a new-branch named `role/company-name`
5. On the new branch, the agent updates the resume as per the changes identified in step 2. (See how these changes will be transferred to the new branch.)
6. Once the resume is updated, the agent can use a certain skill to generate the resume in the required format (pdf, docx, etc.)