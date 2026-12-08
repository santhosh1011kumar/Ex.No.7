# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Name : SANTHOSH KUMAR A
# Register no : 212224230250

### **1. Aim**

To develop a prompt-based application using ChatGPT that helps users organize daily tasks, schedule reminders, generate wellness tips, and answer general queries through natural language interaction. The experiment demonstrates the progression from simple to advanced prompt designs and their corresponding outputs.

### **2. AI Tools Required**

1. ChatGPT – For prompt creation and natural language processing.
2. Google Gemini – For alternative prompt testing (optional).
3. Python – For developing a simple command-line interface (optional).
4. Jupyter Notebook / VS Code – For implementation and testing.

### **3. Explanation**

A prompt-based application uses instructions given to a Large Language Model (LLM) to perform specific tasks. In this experiment, ChatGPT is used to develop a Personal Productivity Assistant that helps users manage their daily activities efficiently.

The assistant uses natural language processing to understand user requests and provide relevant responses.

The main features include:

- **Daily Task Manager:** Accepts tasks, organizes them based on priority and deadlines, and provides daily summaries.
- **Smart Scheduler:** Helps schedule activities, manage reminders, and identify overlapping appointments.
- **Wellness Tips Generator:** Suggests hydration, exercise, healthy habits, and screen-time breaks.
- **General Query Assistant:** Answers general questions and provides useful information.
- **Preference Adaptation:** Adjusts responses based on user feedback and preferences.

### **4. Procedure**

1. Define the core requirements of a personal productivity assistant.
2. Construct prompts for different productivity tasks using ChatGPT.
3. Test simple, intermediate, and advanced prompt designs.
4. Simulate natural language interactions with the assistant.
5. Collect user feedback and modify the prompts.
6. Implement basic memory to adapt responses according to user preferences.
7. Evaluate the generated outputs.

### **5. Implementation – Prompt Design and Outputs**

**Step 1: Simple Prompt**

Prompt:

```
Act as a personal productivity assistant.
Help me organize my daily tasks and provide
useful suggestions for managing my time.
```

Expected Output:

```
Personal Productivity Assistant

1. Complete college assignments.
2. Study for upcoming examinations.
3. Practice programming.
4. Review daily activities.
5. Take regular breaks.

Suggestion:
Prioritize important tasks and complete them
one by one.
```

**Step 2: Intermediate Prompt**

Prompt:

```
Act as an intelligent productivity assistant.
Organize my daily tasks based on priority and time.

My tasks:
1. Complete Python assignment - 10 AM
2. Study DBMS - 12 PM
3. Practice Java programming - 3 PM
4. Complete project work - 5 PM

Display the tasks in a structured schedule
and provide time management suggestions.
```

Expected Output:

**Daily Productivity Schedule**

| Time     | Task              | Priority |
| -------- | ----------------- | -------- |
| 10:00 AM | Python Assignment | High     |
| 12:00 PM | Study DBMS        | High     |
| 3:00 PM  | Java Programming  | Medium   |
| 5:00 PM  | Project Work      | High     |

**Suggestions:**

- Complete high-priority tasks first.
- Take short breaks between study sessions.
- Review completed tasks at the end of the day.

**Step 3: Advanced Prompt**

Prompt:

```
You are an intelligent AI-powered personal productivity
assistant.

Your responsibilities are:

1. Manage daily tasks and deadlines.
2. Organize tasks according to priority.
3. Schedule reminders.
4. Suggest wellness tips.
5. Answer general queries.
6. Adapt recommendations based on user preferences.

User preferences:
- Prefers studying in the morning.
- Wants short breaks between tasks.
- Prefers simple daily schedules.

User request:
Prepare a daily productivity plan that includes
college studies, programming practice, project work,
breaks, and wellness activities.

Provide the output in a structured format.
```

Expected Output:

**Personal Productivity Assistant – Daily Plan**

| Time     | Activity                    |
| -------- | --------------------------- |
| 7:00 AM  | Wake up and morning routine |
| 8:00 AM  | College studies             |
| 10:00 AM | Short break                 |
| 10:15 AM | Programming practice        |
| 12:00 PM | Lunch break                 |
| 2:00 PM  | Project development         |
| 4:00 PM  | Revision and assignments    |
| 5:00 PM  | Exercise and relaxation     |
| 8:00 PM  | Review completed tasks      |

**Wellness Tips:**

- Drink sufficient water throughout the day.
- Take a 5-minute break after focused study sessions.
- Avoid excessive screen time.
- Maintain a regular sleep schedule.

### **6. Natural Language Interaction**

The assistant can understand user requests in natural language.

**Example 1: Adding a Task**

User:

```
Remind me to complete my Python assignment at 6 PM.
```

Assistant:

```
Task added:
Complete Python assignment.

Scheduled time: 6:00 PM
Priority: High
```

**Example 2: Wellness Suggestions**

User:

```
Suggest some wellness tips for a student.
```

Assistant:

```
1. Drink enough water.
2. Exercise for at least 20 minutes.
3. Take regular study breaks.
4. Maintain proper sleep.
5. Avoid continuous screen usage.
```

**Example 3: Daily Summary**

User:

```
Give me a summary of my daily tasks.
```

Assistant:

```
Daily Task Summary:

Completed:
- Python assignment
- DBMS revision

Pending:
- Java programming practice
- Project development

Suggestion:
Complete pending tasks according to their priority.
```

### **7. Prompt Design Comparison**

| Prompt Type  | Characteristics                                         | Output                         |
| ------------ | ------------------------------------------------------- | ------------------------------ |
| Simple       | Basic instructions                                      | General task suggestions       |
| Intermediate | Includes tasks and timings                              | Organized daily schedule       |
| Advanced     | Includes persona, preferences and multiple requirements | Personalized productivity plan |

### **8. Observation and Analysis**

The experiment demonstrates that the quality of the output improves when prompts contain clear instructions, user preferences, context, and expected output formats.

- Simple prompts generate general responses.
- Intermediate prompts provide more structured responses.
- Advanced prompts generate detailed and personalized responses.
- User feedback helps improve the relevance of future responses.
- Memory can help retain preferences across interactions when supported and enabled.

**Note:** The prompts can generate reminder suggestions and schedules, but actual notifications require integration with a calendar or reminder application.

### **9. Conclusion**

The experiment successfully demonstrated the development of a prompt-based Personal Productivity Assistant using ChatGPT. Different prompt designs were tested, starting from simple instructions to advanced prompts containing user preferences and multiple requirements.

The assistant demonstrated daily task management, smart scheduling, wellness recommendations, and natural language interaction. The experiment helped understand prompt engineering techniques and the importance of providing clear instructions and contextual information to obtain better outputs from Large Language Models.

### **10. Result**

The prompt-based Personal Productivity Assistant was successfully designed and tested using ChatGPT. Simple, intermediate, and advanced prompts were implemented, and their corresponding outputs were generated successfully. The experiment demonstrated how prompt engineering can be used to develop intelligent applications for managing daily activities and improving personal productivity.
