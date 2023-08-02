### Outline:

* not just a todo list app
* powered by generative AI - LLM falcon40b or GPT openAI
* auto suggests peer tasks (if a user adds 'book dental appointment' as a task, suggest 'taking medicine' at recurrence as a peer task)
* combine tasks for higher throughput
* enhances current task in hand (LLM suggests how to split tasks with efficiency)
* prioritise and deprioritise tasks with reason

### Technology:

* react + TS with airbnb linting
* auth0 authentication
* openAI integration
* Ant UI component library
* useQuery for handling requests
* ErrorBoundary
* graphQL endpoint which connects to DB
* MongoDB datastore
* Mongoose models
* Render for webservice
* Netlify for Client

### Functionality:

* add only upto 7 tasks (cognitive threshold. source: Miller, Galanter 1960 research paper)
* can mark task as complete. Eventually removes it.
* AI - auto-suggest peer task
* AI - simplify tasks
* AI - split task