# Learning Workflow

This project follows a 4-step loop to ensure the agent actually learns the logic behind the data:

1. **Setup:** The AI generates a unique business scenario and its corresponding database schema.
2. **Practice:** The trainee performs data cleaning in Excel or writes a SQL query in the sandbox environment.
3. **Evaluation:** The system compares the trainee's result with the `solution_query` provided in the background.
4. **Feedback:** Instead of just saying "Correct/Incorrect," the AI explains the specific logical gap (e.g., "Your filter is correct, but you are not grouping the data by month").
