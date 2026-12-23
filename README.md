# Satyam More

I'm a **Python backend developer** in Maharashtra, India. I build REST APIs with **FastAPI**, **Flask** and **MySQL**. I'm pursuing a Master of Computer Applications at Government College of Engineering, Karad.

[Portfolio](https://satyam-more-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/satyam-more/)

## Selected projects

### [SysPilot](https://github.com/satyam-more/SysPilot) · Linux diagnostics

Ask “Which apps are using the most memory?” and SysPilot checks the running processes on your machine. Two teammates and I built it for the Alexa+ track of the Amazon Developer Hackathon.

The FastAPI assistant can call [39 tools](https://github.com/satyam-more/SysPilot/blob/main/backend/mcp_server/agent_tools.py). A [Model Context Protocol (MCP) server](https://github.com/satyam-more/SysPilot/blob/main/backend/mcp_server/server.py) exposes the diagnostics to other clients. Fixes that change the system require one-time approval, which expires after five minutes. The [pytest suite](https://github.com/satyam-more/SysPilot/blob/main/tests/unit/test_actions.py) checks that blocked commands stay blocked and approvals cannot be reused.

### [Smart Finance Manager](https://github.com/satyam-more/Smart-Finance-Manager) · Savings goals

During my six-month Python internship at Innovation Soft Solutions, I built a [Flask API](https://github.com/satyam-more/Smart-Finance-Manager/blob/main/backend/app.py) that tracks financial profiles and savings goals in MySQL. I trained and tested a [scikit-learn decision tree](https://github.com/satyam-more/Smart-Finance-Manager/blob/main/backend/prediction_model.py) on 2,000 synthetic records to estimate whether a user could meet a savings target by a given date.

### [Fashion Hub](https://github.com/satyam-more/Fashion-Hub) · E-commerce

I built the product, cart and order APIs with Node.js and Express.js. The [checkout code](https://github.com/satyam-more/Fashion-Hub/blob/main/backend/routes/orders.js) saves the order and updates stock in a single MySQL transaction. If checkout fails, both changes roll back.
