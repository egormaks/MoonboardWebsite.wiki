Project:
	Website for logging climbing information for the Moonboard.
	
	Features:
		- Be able to create and sign in to a profile where you
		log sent climbs and attach videos if desired (hosted by Amazon S3), save projects 
		and take down notes for sessions spent, save multiple lists of climbs, etc.
		- Real-time updates to the leaderboard and route DB(WebSockets, Server-Sent Events).
		- Authenticate user credentials via third-party authentication services 
		(also use HTTPS encryption and input validation).
		- Visualize sent grades, initially by frequency but with the option
		to break down further by attempts.
		- Have support for searching for climbs and visualizing them.
		- Display a leaderboard for all users on the platform.
		- Have support for MB16/17/19 climbs.
		
	Tech Stack:
		Production Environment:
			- Railway
			- Docker for front-end, back-end, and DB containerization.
		Backend:
			- Python
		Frontend:
			- React
				- Auth0 SDK for user authentication
				- Bootstrap 
			- HTML/CSS/JS
		Database:
			- PostgreSQL (hosted on AWS RDS) 