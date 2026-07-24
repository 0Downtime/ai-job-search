# Search Queries for Job Scraper

## Installed portal CLIs (primary for /scrape)

/scrape discovers every portal skill under .agents/skills/*/SKILL.md and runs its CLI first.
Shipped country-agnostic CLIs include linkedin-search and freehire-search.

The site: query templates below are the WebSearch fallback.

## Search Sites

Primary:
- **linkedin.com/jobs** - LinkedIn job listings (filter: United States / Remote); covered by linkedin-search CLI
- **seek.com.au** - N/A (US market)
- **indeed.com** - major US job board (WebSearch fallback)
- **usa.jobs** - federal government jobs

Secondary (company career pages via Google):
- Direct Google searches with site: filters for known target companies

## Query Categories

Queries are grouped by priority. Each query should be combined with location terms where the site supports it.

### Priority 1: Cloud Platform / DevOps Engineering

These match the strongest and most desired career direction.

```
site:linkedin.com/jobs "Cloud Platform Engineer" "United States"
site:linkedin.com/jobs "DevOps Engineer" "Remote" OR "Baltimore" OR "Washington DC"
site:linkedin.com/jobs "Azure Architect" "Remote"
site:linkedin.com/jobs "Site Reliability Engineer" "Remote"
site:linkedin.com/jobs "Infrastructure Engineer" "$200,000"
```

### Priority 2: Infrastructure as Code / Automation

These match domain expertise in IaC and automation.

```
site:linkedin.com/jobs "Terraform Engineer" "Remote" OR "United States"
site:linkedin.com/jobs "Infrastructure as Code" "Azure"
site:linkedin.com/jobs "Platform Engineer" "Kubernetes"
site:linkedin.com/jobs "Automation Engineer" "PowerShell" "Remote"
```

### Priority 3: Cloud Security / Zero-Trust Architecture

Adjacent roles leveraging security expertise.

```
site:linkedin.com/jobs "Cloud Security Engineer" "Azure"
site:linkedin.com/jobs "DevSecOps Engineer" "Remote"
site:linkedin.com/jobs "Zero Trust Architect" "Remote"
site:linkedin.com/jobs "Security Architect" "NIST"
```

### Priority 4: Senior IT Leadership / Management

Wider net for leadership roles.

```
site:linkedin.com/jobs "Director of Cloud Engineering" "Remote"
site:linkedin.com/jobs "Principal Engineer" "Azure" "Remote"
site:linkedin.com/jobs "IT Director" "Baltimore" OR "Washington DC"
site:linkedin.com/jobs "VP Engineering" "Remote"
```

## Location Filter

When evaluating results, verify the job location is within acceptable range:
- Remote (preferred)
- Baltimore, MD and surrounding areas (Anne Arundel County)
- Washington, DC and surrounding areas
- Hybrid: DC/Baltimore metro with flexible remote
- Nationwide remote (willing to travel occasionally)

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Salary Filter

Target roles with base salary $180,000+ or total compensation $200,000+. Flag roles that do not list salary as "salary unlisted - verify before applying".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus.
