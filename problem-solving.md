# Cross-Disciplinary Problem-Solving
## Overview
My approach to problem-solving combines broad technical knowledge, cross-disciplinary thinking, independent research, and practical execution.

I am comfortable working outside my immediate areas of expertise, learning unfamiliar technologies, and connecting technical possibilities with organizational and business needs.

I approach problems by first understanding the people, processes, and constraints involved. Rather than immediately introducing a solution, I seek to understand how an organization currently operates, where its challenges originate, and what improvements would provide meaningful value.

I place particular importance on evidence over assumptions. Whether evaluating a startup idea or improving an organization's operations, I distinguish between what people say they want and what their actions demonstrate. I prefer practical solutions that address validated needs over unnecessary technical complexity.

My professional orientation is predominantly generalist, supported by deeper expertise in engineering, enterprise networking, and cybersecurity. This combination allows me to understand unfamiliar problems, recognize connections across disciplines, and apply specialized knowledge where appropriate.

## Organizational Leadership and Cross-Functional Problem-Solving
### Second Chance Dog Rescue
Since October 2025, I have served as a Board Member-at-Large for Second Chance Dog Rescue, a San Diego nonprofit organization.

My involvement extends beyond board participation. I participate in discussions concerning organizational strategy and governance and work closely with the President and Executive Director on operational and technology needs.

This role provides opportunities to understand organizational challenges from multiple perspectives, including governance, administration, operational processes, technology, and resource constraints.

My contributions demonstrate three complementary dimensions of organizational problem-solving:
Organizational involvement: Participating in governance and strategic discussions and working with organizational leadership.
Operational problem-solving: Understanding existing processes, identifying inefficiencies, evaluating alternatives, and developing practical improvements.
Technical execution: Independently researching, designing, and implementing technology solutions when hands-on execution is the most effective approach.

The following examples illustrate how I apply these capabilities.

Organizational Technology and Workflow Modernization
I became the organization's Google Workspace administrator and took responsibility for improving how its information and administrative processes were managed.

Previously, organizational documents and forms relied heavily on personal Google Drive accounts. I established Shared Drives to provide centralized organizational document management and used Google Groups to manage access according to organizational roles.

I also modernized several administrative workflows involving adoption, volunteer, foster, and reimbursement processes.

The previous forms were maintained in a personal Gmail account and lacked a centralized organizational structure. I recreated them using Google Forms and integrated them with Google Sheets and Google Apps Script.

The resulting automation:
Processes form submissions through Google Sheets.
Populates Google Docs templates with submitted information.
Generates PDF documents automatically.
Distributes notification emails through Google Groups with attached PDF.

This replaced portions of a manually managed process with a more centralized and automated workflow using tools already available to the organization.

The work demonstrates my ability to understand administrative requirements, organize information access, and apply automation to reduce repetitive operational tasks.

Newsletter Platform and Cost Optimization
The organization was initially spending approximately $240 per month on Mailchimp.

I first consolidated its campaigns and addressed duplicate contacts to reduce unnecessary subscription costs. I also improved the unsubscribe process to support compliance requirements.

These changes reduced the monthly expense to approximately $140, but the newsletter was still generating only around a 10% average email open rate among approximately 10,000 subscribers.

I subsequently recommended and migrated the newsletter to Substack.

The migration eliminated the recurring platform subscription expense. The resulting subscriber base was approximately 6,000 following unsubscribes, while the reported average email open rate increased to more than 60%.

This demonstrates my willingness to reconsider an existing technology choice when incremental optimization does not adequately address the underlying problem.

It also illustrates how I evaluate technology decisions in terms of both operational effectiveness and financial impact rather than simply maintaining an existing platform.

Website Architecture and Modernization
The organization's previous WordPress website presented several operational and technical challenges.

The site used an unmaintained free theme that was difficult to modify and presented PHP compatibility and maintenance concerns. The website was also poorly organized, difficult to navigate, and not adequately responsive on mobile devices.

The organization was spending more than $470 annually on hosting and related services, including security products and services that were not justified by the requirements of its static public website without user login functionality.

Rather than continuing to maintain the legacy environment, I independently researched and implemented a replacement architecture.

The new website uses:
React.js for the frontend application.
Tailwind CSS for styling.
GitHub for source code management.
Cloudflare for hosting and deployment.
Cloudflare Workers for server-side API integration.
Environment variables for configuration management.
RescueGroups.org APIs to retrieve and display available dogs.

I implemented the API integration through Cloudflare Workers so that API requests and associated configuration could be handled outside the public frontend.

Before undertaking this migration, I had limited GitHub experience and no prior Cloudflare experience. I independently researched and learned the technologies necessary to design, develop, deploy, and operate the replacement website.

The replacement eliminated the previous WordPress and GoDaddy hosting arrangement and reduced annual website expenses from more than $470 to approximately $25 for domain registration. Cloudflare hosting and SSL are provided at no cost.

The project demonstrates my ability to evaluate legacy technology, independently learn unfamiliar platforms, design an alternative architecture, integrate external APIs, and deliver a working solution under nonprofit budget constraints.

Technology Evaluation and Knowledge Management
I introduced Google NotebookLM to organizational leadership as a potential tool for knowledge management.

The initial objective is to explore whether the platform can provide practical value in organizing and accessing organizational knowledge.

This is currently an exploratory initiative rather than an established organizational solution. The organization is evaluating the usefulness of the proposed application and whether additional use cases can be identified.

If the technology does not address a meaningful organizational need, I see no reason to continue using it simply because it is available.

This reflects my broader approach to technology adoption: evaluate the problem first, determine whether a tool provides practical value, and avoid introducing unnecessary complexity.

## Personal AI Infrastructure and Automation
I independently designed and deployed a personal AI infrastructure environment on an Ubuntu virtual private server hosted in Oracle Cloud Infrastructure (OCI).

The environment runs OpenClaw and OpenCode in separate Docker containers, with outbound-only internet connectivity through an OCI NAT Gateway. I use Tailscale to establish secure remote access from my personal computer to the Ubuntu server.

OpenClaw integration:
Integrated OpenClaw with my personal Google Workspace account, enabling it to create Google Docs and access designated Google Drive folders.
Integrated OpenClaw with Discord as a bot interface for conversational interaction and task execution without needing to access the Ubuntu server directly.
Configured OpenRouter to provide access to multiple large language models (LLMs).

OpenCode integration:
Deployed OpenCode in a separate Docker container.
Integrated OpenCode with OpenAI's API through the OpenAI developer platform (OpenAI Console).

Infrastructure and deployment:
Oracle Cloud Infrastructure (OCI)
Ubuntu Linux
Docker containerization
NAT Gateway and outbound-only network connectivity
Tailscale for remote access
Google Workspace API integration
Discord bot integration
LLM provider integration and configuration

I document individual deployment experiences, configuration decisions, and technical lessons learned through my Substack publications.
OpenClaw: https://tran0422.substack.com/p/ai-stack-deploy-openclaw
OpenCode: https://tran0422.substack.com/p/deploying-opencode-on-ubuntu-vps

This initiative reflects my interest in independently exploring emerging technologies, understanding their underlying infrastructure, and integrating them into practical personal workflows.

## Startup and Product Thinking
I have a particular interest in the startup ecosystem and enjoy helping founders and startup teams think through product ideas, technical decisions, and business considerations.

My approach is generally that of a technically informed generalist rather than an industry-specific business consultant.

My startup-related discussions have primarily occurred through participation in Startup Weekend and interactions with founders and other participants in the startup community. I have not established a formal consulting or startup advisory practice.

### Problem and Customer Validation
When evaluating a startup idea, my first question is: What pain is the startup solving?

I want to understand:
Who experiences the problem?
How significant is the problem for those experiencing it?
Have potential customers validated the problem through actual interactions?
Have customers interacted with the prototype?
What evidence demonstrates that customers want the solution?
Are users adopting the product, returning to use it, or paying for it?

I distinguish between positive feedback and actual demand. People expressing enthusiasm, offering compliments, or indicating hypothetical interest does not establish that they will use or purchase a product.

I consider demonstrated product usage, growing adoption, and paying customers much stronger indicators of demand.

I also do not prioritize competitive research before establishing whether the underlying problem is real. The existence of competitors does not automatically invalidate an opportunity. Evidence of actual customer adoption is more meaningful than simply discovering that another company offers something similar.

Once meaningful adoption or paying customers exist, I encourage founders to consider how they will reach additional customers, acquire users, and turn demonstrated demand into sustainable growth. I find it important to consider these questions alongside product development rather than treating them as an afterthought.

### Questioning Assumptions and Helping Founders Think Through Problems
When I notice an overlooked consideration, I prefer to ask the founder to help me understand the reasoning behind their decisions rather than immediately prescribe an alternative.
I want to understand whether the consideration has already been evaluated and whether there is a valid reason for the current approach.

If a genuine gap exists, I encourage the founder to address it before proceeding.
This approach emphasizes helping founders examine their own assumptions and make informed decisions rather than simply providing answers.

### Entrepreneurial Initiative and Community Leadership
I enjoy the startup ecosystem and have participated in initiatives that bring entrepreneurs, mentors, and the broader technology community together.

My involvement with Startup Weekend San Diego demonstrates my ability to take initiative, organize complex activities, make financial and operational decisions, and deliver outcomes with limited resources.

Startup Weekend San Diego — October 2025
I participated in Startup Weekend in 2013 in Syracuse and wanted to bring the event back to San Diego.

The event had been absent from San Diego since 2018. Instead of waiting, I began asking about it during networking events. I eventually connected with people who had organized earlier editions and were no longer interested in leading the initiative. They encouraged me to organize it myself.

I subsequently became the official Lead Organizer for the October 2025 event.
I had full financial and operational decision-making authority over the event.

My responsibilities included:
Making event date and ticket-pricing decisions.
Evaluating financial viability.
Researching and securing a venue.
Promoting the event through local networking and community outreach.
Developing relationships with mentors and other startup community members.
Managing the event schedule and run of show.
Coordinating mentors and keeping teams on schedule.
Encouraging participants to form teams and continue developing their ideas.
Managing catering, food logistics, and event cleanup.

I personally fronted the initial event expenses, which I needed to recover through ticket sales and sponsorships.
Despite concerns from some community members that the $139 ticket price was expensive, the event attracted 24 participants and finished with an approximately $1,600 surplus.

The surplus represented the event's financial result, not personal profit.
The experience also strengthened my relationships within the San Diego startup ecosystem.

Startup San Diego subsequently expressed confidence in my ability to organize additional events under its banner, reflecting the trust established through my financial and operational management of the event.

This experience demonstrates initiative, financial accountability, resource coordination, community relationship development, and the ability to turn an idea into an operational event.

### Flexibility in Engagement and Execution
I am comfortable contributing at different levels of a problem-solving engagement.

Depending on the situation, I can:
Provide technical or strategic guidance while others handle implementation.
Work collaboratively with stakeholders to investigate problems and evaluate alternatives.
Research unfamiliar technologies and develop implementation plans.
Personally execute technical solutions from initial design through deployment.
Coordinate people, resources, and operational activities to deliver an outcome.

I do not require every problem to become a hands-on technical project. Equally, I am comfortable taking ownership of implementation when that is the most practical way to achieve the desired result.

My preference is to contribute where my knowledge and abilities provide the greatest value, regardless of whether that involves advising, researching, designing, coordinating, or implementing.

### Professional Orientation and Engagement Approach
My primary professional orientation is that of a generalist problem-solver, supported by deeper technical specialization and experience taking organizational initiative.

As a qualitative self-assessment, I would describe my professional orientation approximately as:
60% Generalist Problem-Solver: Understanding unfamiliar problems, connecting disciplines, evaluating alternatives, and identifying practical solutions.
30% Technical Specialist: Applying deeper technical knowledge in engineering, enterprise networking, cybersecurity, and infrastructure.
10% Organizational Leader: Participating in organizational decision-making, coordinating people and resources, and taking responsibility for operational outcomes.

These percentages describe how I perceive my professional orientation. They are not formal competency measurements.

I am comfortable contributing at different levels depending on the needs of an organization or project. This can involve evaluating problems, providing guidance, collaborating with stakeholders, researching unfamiliar technologies, designing solutions, personally implementing them, or coordinating resources and people to deliver an outcome.

I am particularly interested in opportunities where technical understanding, product thinking, organizational awareness, and practical execution intersect.

### Relationship to Other Professional Experience
My cross-disciplinary problem-solving capabilities are supported by technical experience in multiple professional domains.

The following documents provide more detailed evidence of that expertise:
experience/mechanical-engineering.md — Mechanical engineering career at Naval Nuclear Laboratory and General Atomics.
experience/network-security.md — Enterprise networking, network security architecture, firewall engineering, cloud networking, and related technical responsibilities.

Those documents describe the technical knowledge and accomplishments developed throughout my employment history. This document focuses on how I apply knowledge across disciplines, approach unfamiliar problems, evaluate opportunities, and deliver practical organizational and technical outcomes.

My startup-related advisory contributions have primarily occurred through Startup Weekend and networking interactions. I have not established a formal consulting or startup advisory practice.
