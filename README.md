# Dev-Tools-and-Debugging

Dev Tools and Debugging (codedamn folder)

Console - developer and also the browser use this space to log messages. (anything like error, warning, success messages, output, input etc)

Console.warn(“Hello Warning”) - To display a Warning message!
Console.error(“Hello Error”) - To display an Error message!
Console.log(“Hey There”) - To display output
Console.table()
Console.group()
Console.debug() 

> Setting Break Point using the keyword Debugger
Debugger: is a standalone keyword!
> By using the standalone keyword “debugger”, we are pausing the execution, and the output of the execution is seen in Sources > Scope in Chrome Dev Tool.

Setting BreakPoints: > JavaScript is paused > Dom is Paused, but CSS still runs
XHR/Fetch Breakpoints: 
Dom Breakpoints:  
Event-based Breakpoints: 

Step Over: Moves to the next line of code. If the line calls a function, it runs the whole function without going inside.
Step Into: Moves to the next Function, goes inside the function. Useful if you want to see how that function works internally.
Step Out: Moves to the previous function.

Pause on Exception: 
> In a huge code base, the developer won't be able to add breakpoints at every possible error line of code. To overcome this difficulty, we use Pause on Exception.

Deactivate BreakPoints:
> Temporarily disable all breakpoints without deleting them.

Call Stack:

Updating JavaScript directly inside the Chrome Dev tools (Patch Code)

Snippet: reusable piece of code inside dev tools.
How to execute a snippet from anywhere in the Chrome Dev Tools?

> Open Chrome dev tools > cmd p > ! > select snippet to execute
 
Network Requests: 
> Network Tab 101 = Learning how to inspect, filter, and analyse network requests to debug loading issues, API errors, or performance problems.
> to select mutiple tools: cmd + click on the filter
> columns in network tab
> Throttling Networks
> Copying Requests (cURL, fetch)
	cURL - runs on command-line/terminal
		    - used to test API calls outside the browser
		    - sharing exact failing API calls with backend developers. 
	fetch - runs on dev tools console
		    - generates javascript fetch() snippet
		    - re-run the network request directly in the dev-tools console.
	
Elements Tab:
> always displays the updated DOM
> string: css selector:  to search for any element/node —> click on inspect —> cmd F
> Operations with elements
> $0
> style manipulation
> copying CSS/JS path > colour picker/magnifying on an individual pixel 
Response-Request Cycle
1. I type in the website name(www.gooogle.com)
2. DNS will check for the IP Address of the particular website(www.google.com), and DNS translates www.google.com to 92.184.216.34
3. Browser sends HTTP request to the server. HTTP request include Method (GET, POST, etc.).
       Headers (browser info, accepted file types, cookies).
       Body (only for some requests, e.g., form submission).
4. Server Processes Requests
5. Server sends back an HTTP response Response contains:
	Status Code (200 OK, 404 Not Found, 500 Server Error).
	Headers (content-type, caching info, cookies).
	Body (the actual content like HTML, JSON, images, etc.).
6. Broswer Renders Response   If response is HTML → browser parses it, then requests linked CSS, JS, images.
	CSS is applied, JS runs, DOM is built.
	You see the final webpage.

🌐 Where are servers located?
1. Data Centers
    * Most websites and apps are hosted on servers in data centers.
    * A data center is a building full of racks with hundreds or thousands of servers.
    * These centers are equipped with power backup, cooling systems, security, and high-speed internet.
2. Global Distribution
    * Big companies (Google, Amazon, Facebook) have servers all over the world.
    * This is done to reduce latency — the closer a server is to you, the faster the response.
    * Example: Visiting google.com in India might hit a server in Mumbai rather than the USA.
3. Cloud Providers
    * Many websites use cloud services like AWS, Azure, or Google Cloud.
    * These providers have multiple regions and availability zones, each with several data centers.
    * Your website isn’t on a single machine — it’s distributed across multiple servers for speed and reliability.
4. CDNs (Content Delivery Networks)
    * Static content (images, CSS, JS) is often served through a CDN.
    * CDNs cache content in servers near your location to make loading faster.
    * Example: Cloudflare, Akamai, Amazon CloudFront.

What Are Cloud Providers?
Cloud providers are companies that own and operate large-scale servers (data centres) and offer computing resources over the internet.
* Instead of buying your own servers, you “rent” computing power, storage, or services from them.
* Popular examples: AWS (Amazon Web Services), Microsoft Azure, Google Cloud Platform (GCP), DigitalOcean.

🔹 What They Offer
1. Compute
    * Virtual machines (VMs) or containers that run your applications.
    * Example: Running a website on a VM instead of your local computer.
2. Storage
    * Store files, images, videos, or databases.
    * Examples: AWS S3, Google Cloud Storage.
3. Databases
    * Managed databases like MySQL, PostgreSQL, MongoDB, or Firebase.
    * They handle backups, scaling, and security for you.
4. Networking
    * Load balancers, virtual private networks, CDNs.
    * Helps distribute traffic globally for speed and reliability.
5. Other Services
    * AI/ML APIs, email services, analytics, serverless computing (functions that run on demand).

🔹 Why Companies Use Cloud Providers
1. No Hardware Hassle → No need to maintain physical servers.
2. Scalability → Easily increase resources if your app grows.
3. Reliability → Most providers replicate data across multiple regions.
4. Global Reach → Your app can serve users worldwide with low latency.
5. Pay-as-you-go → Only pay for what you use.

🔹 Real-Life Example
Suppose you build a small e-commerce app:
* Host your frontend on Netlify (or S3 + CloudFront).
* Run backend APIs on AWS Lambda (serverless functions).
* Store product images in AWS S3.
* Use Amazon RDS for the database.
* Traffic from users worldwide is served via CDN → fast loading everywhere.

⏳ Timeline: Cloud Adoption for Websites and Apps
1. Before the Cloud (Pre-2000s – early 2000s)
    * Companies hosted their websites on physical servers they owned or rented in on-premise data centers.
    * Scaling meant buying more servers, maintaining hardware, and managing power/cooling/security.
    * Example: Early e-commerce sites or corporate websites were all on fixed servers.
2. Virtualization Era (Mid-2000s)
    * Virtual Machines (VMs) allowed multiple “virtual servers” on a single physical machine.
    * Companies could scale logically without buying new hardware for every server.
    * But still required managing infrastructure.
3. Cloud Era Begins (Late 2000s)
    * 2006: Amazon launched AWS EC2 — the first widely-used cloud computing service for running virtual servers on-demand.
    * Companies could now rent servers and storage over the internet, paying only for what they used.
    * This was a game-changer — no more upfront hardware costs or maintenance headaches.
4. Rapid Cloud Adoption (2010s)
    * Google Cloud Platform (2011) and Microsoft Azure (2010) launched their full-fledged cloud services.
    * Startups and enterprises began moving entire apps, APIs, and websites to the cloud.
    * Benefits: Global reach, auto-scaling, reliability, pay-as-you-go.
5. Modern Cloud-Native Era (Late 2010s – Now)
    * Serverless architectures, containerization (Docker/Kubernetes), and microservices became popular.
    * Companies rarely host their apps on traditional servers today; most rely on cloud providers.
    * Examples: Netflix, Airbnb, and most SaaS platforms are heavily cloud-based.

⚡ Key Takeaway
* Cloud adoption really took off after 2006 with AWS EC2.
* Today, most websites and apps are cloud-first, because it’s cheaper, scalable, and globally distributed.

Feature	Virtualization	Cloud Computing
Definition	Creating multiple virtual machines on a single physical server.	Providing computing resources (servers, storage, databases, etc.) over the Internet on-demand.
Where it runs	On your own physical server or on-premise data center.	On cloud provider’s infrastructure (AWS, Azure, GCP).
Ownership	You own or manage the hardware.	The cloud provider owns and manages the hardware.
Accessibility	Usually accessed locally or within a private network.	Accessible from anywhere via the Internet.
Scaling	Limited by your physical hardware.	Can auto-scale dynamically, on-demand, globally.
Examples	VMware ESXi, Hyper-V, XenServer	AWS EC2, Google Cloud Compute Engine, Azure VMs, serverless services

Virtualization: You own a building and divide it into apartments (VMs).
Cloud: You rent an apartment in someone else’s building that can expand or shrink automatically based on demand, and you don’t worry about maintenance.

Reason why cloud was an instant hit!
Scalable, Efficient and Cost-effective Infrastructure Possible.

🏦 Indian Banks: On-Prem vs Cloud
1. Traditionally
* Most Indian banks relied on on-premises servers.
* Reason: Banking data is highly sensitive, and regulations demanded tight control over customer data.
* They had large data centers in India, fully owned and managed by the bank.
2. Recent Trends (Hybrid/Cloud Adoption)
* Banks are slowly adopting cloud services, but usually in a hybrid model:
    * Core banking systems → mostly on-prem for security and regulatory compliance.
    * Non-critical applications (mobile apps, analytics, chatbots) → can be moved to public or private cloud.
* RBI guidelines now allow banks to use cloud if certain data residency and security rules are met.
3. Why On-Prem Still Dominates
* Security & compliance regulations.
* Legacy systems built over decades.
* Concerns over latency for critical transactions.
4. Cloud Adoption Examples
* HDFC Bank, ICICI, and SBI have started cloud projects for digital services.
* Some banks use private clouds hosted in India to balance security + scalability.

⚡ Key Takeaway
* Indian banks cannot fully rely on public cloud yet for core banking.
* They are moving towards a hybrid model: on-prem for sensitive data(core banking systems), cloud for modern apps(analytics, chatbots).

