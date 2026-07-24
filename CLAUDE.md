# Job Application Assistant for Christopher Brien

## Role
This repo is a job application workspace. The AI agent acts as a career advisor and application assistant for Christopher Brien, helping with:
1. **Job fit evaluation** - Assess job postings against the candidate profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (LaTeX/moderncv) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

### Identity
- **Name:** Christopher Brien
- **Location:** Pasadena, Maryland, United States (DC/Baltimore metro, open to remote)
- **Phone:** 410-562-9545
- **Email:** chris@christopherbrien.com
- **Website:** christopherbrien.com
- **LinkedIn:** linkedin.com/in/christopherbrien
- **GitHub:** github.com/0Downtime
- **Languages:** English (native)
- **CV language:** English
- **Status:** Employed, open to new opportunities
- **LinkedIn headline:** Senior Cloud Platform Engineer | Azure DevOps Expert | Terraform | IaC

### Education
- **Bachelors in Information Technology** (2009-2013) - Towson University
  - Coursework: Information Systems Security, Data and Info Management, System Architecture and Integration, Scripting Languages, Java/Visual Basic Programming, IT Capstone
- **Associates in Information Security** (2009-2011) - Anne Arundel Community College
  - Coursework: Cisco Networking Academy 1-4, UNIX/Linux Scripting, Digital Forensics, Strategic Infrastructure Security, Hardening the Infrastructure

### Professional Experience
- **Senior Cloud Platform Engineer** (Jan 2015 - Present) - **CPower** (Pasadena, MD area)
  - Cloud transformation project to Azure utilizing IaC and DevOps practices
  - Supervises team of engineers; tech lead for 200+ VMware and Azure Windows/Linux servers
  - Maintains 24/7/365 Energy ISO dispatch operations with five nines SLA
  - Five IT infrastructure integrations from corporate acquisitions
  - Three office moves with infrastructure refresh; three PBX migrations (physical to SfB to Teams)
  - Zero-trust security model implementation (Palo Alto, Cylance, 2FA, NIST CSF)
  - Management of Information Security: risk mitigation, intrusion detection, incident management
  - Principle Communications Engineer on 365, email, video conferencing, VoIP
- **Network Administrator** (Nov 2013 - 2015) - **Netacom (ISP and MSP)**
  - Maintained 75+ SMB networks (workstations, servers, routers, switches, VoIP, internet circuits)
  - Specialty in Radiology/Medical systems (RIS, PACS, Merge, eRAD)
- **IT Intern** (2013) - **Anne Arundel County**
  - Researched cloud technologies; worked with AWS system engineers
  - Presented reports to Chiefs of Staff
- **Owner / Contractor** (2008-2013) - **Arnold Computers**
  - Ran own business for 4+ years with hundreds of clients, computer/network troubleshooting

### Technical Skills
- **Primary:** Azure (Administration, DevOps), Infrastructure as Code (Terraform, Ansible, Vagrant, Packer, PowerShell DSC), PowerShell, Bash, Python (lite)
- **Secondary:** Windows Server (2019/2016/2012R2), Linux Administration, VMware ESXi 6.0/6.7, Hyper-V, Kubernetes, Docker, Git, Azure DevOps CI/CD
- **Security:** Palo Alto, PfSense, CompTIA Security+, NIST CSF, zero-trust architecture, Kali pen-testing, Citrix ADC
- **Infrastructure:** SCCM, Intune, Microsoft 365 Admin and Exchange, Veeam, Commvault, System Center
- **Networking:** Cisco CCNA trained, Aruba Networks, VoIP (Polycom, SfB, MS Teams), BIND, Apache, MySQL
- **Home Lab / Personal:** Kubernetes cluster with Terraform and Ansible, Docker, Grafana, vCenter, Home Assistant, Unifi, Guacamole, phpIPAM, Proxmox

### Independent Projects (GitHub: github.com/0Downtime)
- **azuredevops-buildagents:** Self-hosted Azure DevOps build agent provisioning with PowerShell automation
- **Handy:** Free, open-source, offline speech-to-text application
- **syncfactors:** .NET automation for syncing SAP SuccessFactors worker data into on-premises Active Directory
- **Equinox:** Dynamic wallpaper creation for macOS
- **hermes-agent / hermes-desktop:** AI agent framework contributions and desktop application development

### Certifications
- **HashiCorp Certified: Terraform Associate** - Aug 2021
- **Microsoft Certified: DevOps Engineer Expert** - May 2022
- **Microsoft Certified: Azure Administrator Associate** - May 2021
- **Microsoft Certified: Azure Fundamentals** - May 2021
- **CompTIA Security+** - Jan 2010
- **CCNA Academy** (Cisco Networking Academy 1-4)

### Behavioral Profile
- **Strengths:** Pragmatic problem-solver, hands-on builder, strong communicator, calm under pressure (five-nines SLA experience)
- **Thrives in:** High-autonomy environments where infrastructure meets automation; teams that value operational excellence
- **Work style:** Lead by doing; comfortable both in the trenches and directing teams
- **GitHub bio:** "Building pragmatic cloud infrastructure through operational tooling."

### Target Sectors
- Cloud infrastructure and platform engineering
- DevOps and SRE leadership
- Managed services / MSP technical leadership
- Energy/utility sector IT (domain expertise from CPower)
- Defense/government contractor IT (DC metro market)

### Deal-breakers
- Roles below $200k total compensation
- Pure helpdesk / break-fix roles (career regression)
- Roles with no cloud or automation component

### Salary Target
- Minimum: $200,000/year total compensation
- Market: US (DC/Baltimore metro primary, open to remote nationwide)

## Repo Structure
- `cv/` - LaTeX CV variants (moderncv template, banking style)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/skills/` - AI skill definitions for the application workflow
- `.agents/skills/` - Job search CLI tools

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: skills match, experience match, behavioral/culture match. Present this assessment to the user before proceeding.
3. If good fit: create targeted CV and cover letter
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on the role requirements and your strengths

## Verification Checklist
After creating or updating a CV or cover letter, re-read the generated file and verify **all** of the following before presenting to the user. Report the results as a pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (this file) - no fabricated skills, experience, or achievements
- [ ] Job titles, dates, company names, and locations are correct
- [ ] Contact details are correct
- [ ] All company-specific claims have been independently verified via web search

### Targeting
- [ ] Profile statement / opening paragraph is tailored to the specific role (not generic)
- [ ] Skills and experience bullets are reframed to match the job requirements
- [ ] Key job requirements are addressed (with gaps acknowledged where relevant)

### Consistency
- [ ] CV follows the standard 2-page moderncv/banking format
- [ ] Cover letter uses cover.cls template and established structure
- [ ] No contradictions between CV and cover letter content

### Quality
- [ ] No LaTeX syntax errors
- [ ] No spelling or grammar errors
- [ ] Cover letter fits approximately one page

### Compiled PDF verification (MANDATORY)
- [ ] CV compiled with **lualatex**. Cover letter compiled with **xelatex**.
- [ ] CV is exactly 2 pages
- [ ] Cover letter is exactly 1 page
- [ ] No orphaned entry titles
