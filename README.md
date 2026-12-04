# Deploying an Online Doctor's Clinic Application on Cloud (LiveDocApp)

Course-end Project 2, Cloud Architect

I chose Azure for this project and went with the PaaS route (Approach 1 in the lab solution document): App Service, a CDN, Traffic Manager and Azure DNS, plus a storage account and a VM for the file share requirement. This README covers what I built, why I built it that way, and where the sandbox stopped me.

Screenshots are in the `screenshots/` folder and are referenced by number. The storage account key is not shown in any of them.

---

## 1. The problem and my solution

LiveDocApp is a patient appointment website. After launch, patients around the world said pages were slow. The static pages were being served from one server, so anyone far from it waited longer.

My fix has three layers, each solving a different part of the problem:

1. **Static content in Azure Storage, fronted by a CDN.** A CDN keeps copies of the files on servers around the world, so a visitor gets them from a nearby location.
2. **The site deployed on App Service in two regions.** This gives the application more than one place to run.
3. **Traffic Manager on top.** This balances traffic at the DNS level, as the brief asks. It decides which region to send each visitor to before any web traffic flows.

### Architecture

```
Visitor
   |
   |-- static files --> Azure Front Door (CDN) --> Storage static website (storelivdoc1234)
   |
   |-- application ---> Traffic Manager (DNS, Performance routing)
                            |-- App Service, West US 2  (livedoc-wus-1234)
                            |-- App Service, West US 3  (livedoc-wus3-1234)

Team files --> Azure Files share (teamshare) --> mounted on a Windows VM (vm-livedoc-01)
Optional friendly name --> Azure DNS zone (livedoc-demo.com) --> CNAME to Traffic Manager
```

### Why PaaS and not IaaS

The lab offers both. I picked App Service (PaaS) because Azure patches and runs the web server for me. With a VM I would manage Windows updates, IIS and scaling myself, which is more work and more risk for a site that is only serving HTML. I still built one VM, because the brief asks for a VM connected to the file share.

---

## 2. Environment

| Item | Value |
|---|---|
| Cloud | Microsoft Azure (Simplilearn sandbox) |
| Resource group | `ODL-az-2502624` (East US), pre-created by the lab |
| Tags on resources | `env=prod`, `owner=Funso`, `project=livedocapp` |

![Resource group](screenshots/01-resource-group.PNG)

I applied tags at creation time on every resource I made. A tag is a name and value label. Tags matter here because cost reports can be grouped by tag later, but only for spend after the tag is applied, so they have to be there from the start.

---

## 3. Build steps

### 3.1 The application files

The downloaded code contained `app.js`, `appform.html`, `package.json` and `page.html`. Three things I found:

- **No `index.html`.** The landing page is `appform.html`, the appointment form. Static hosting and IIS both look for a default file named `index.html` when someone opens the bare URL, so I made a copy of `appform.html` called `index.html`.
- **`app.js` is a Node "Hello World" server** that never touches the HTML files. I left it out of the deployment. If it had gone into a Windows App Service, the platform could have detected it as a Node app and served "Hello World" instead of the form.
- **The Submit button did nothing.** The `<form>` tag had no destination, so it just reloaded the form with the answers in the URL. I changed it to `<form action="page.html">` in both `index.html` and `appform.html`, and Submit now goes to the thank-you page.

I kept the original `app.js` and `package.json` in `original-download/` in this repo for reference.

### 3.2 Storage account and static website (requirement 3)

I created storage account `storelivdoc1234` in East US (Standard performance, RA-GRS redundancy) with the three tags.

![Storage account overview](screenshots/02-storage-account-overview.PNG)
![Storage tags](screenshots/03-storage-tags.PNG)

Then I enabled **Static website** with `index.html` as the index document. This makes blob storage act as a simple web server for files that never change, which is exactly the static content the brief talks about. Azure creates a container called `$web` for these files.

I uploaded `index.html`, `appform.html` and `page.html` to `$web`.

![Static website enabled](screenshots/04-static-website-enabled.PNG)
![Files in $web](screenshots/05-web-container-files.PNG)

The site worked from the storage endpoint: the form loads, and Submit lands on the thank-you page.

![Live form](screenshots/06-live-form.PNG)
![Live thank-you page](screenshots/07-live-thankyou.PNG)

### 3.3 File share for teammates (requirement 5)

I created an Azure Files share called `teamshare` in the same storage account and uploaded two files (`team-notes.txt` and `patient-intake-checklist.txt`).

I used a file share and not a blob container because a file share speaks SMB, the protocol Windows uses for network drives. Blob containers are meant for web content. SMB means the share can be mounted like a normal drive, which is requirement 6.

![File share with files](screenshots/08-file-share-files.PNG)
![Connect script (key hidden)](screenshots/09-file-share-connect-script.PNG)

### 3.4 App Service in two regions

An **App Service plan** is the compute I pay for (the server size and region). A **web app** is the website running on that plan.

| | Web app 1 | Web app 2 |
|---|---|---|
| Name | `livedoc-wus-1234` | `livedoc-wus3-1234` |
| Region | West US 2 | West US 3 |
| OS and runtime | Windows, ASP.NET V4.8 | Windows, ASP.NET V4.8 |
| Plan tier | Standard S1 | Standard S1 |

I picked Windows with ASP.NET because it runs IIS, which serves `index.html` automatically. I turned Application Insights off, as the lab guide says.

![App Service plan](screenshots/10-app-service-plan.PNG)
![Web app overview](screenshots/11-web-app-overview.PNG)
![Web app tags](screenshots/12-web-app-tags.PNG)

**Deployment method.** The lab solution uses the Deployment Center with GitHub. I used **zip deploy through Kudu** (the web app's built-in admin site, at `<appname>.scm.azurewebsites.net/ZipDeployUI`) instead. I zipped only the three HTML files and dropped the zip onto the page. This kept `app.js` and `package.json` out of the web root, for the reason in 3.1. The code is also in this GitHub repo.

![Deployment](screenshots/13-github-deployment.PNG)
![Web app live](screenshots/14-web-app-live.PNG)

I repeated the same deployment for the second web app.

![Second web app](screenshots/19-second-web-app.PNG)

### 3.5 CDN endpoint (requirement 4)

The classic Azure CDN is retired, so I used **Azure Front Door Standard**, which is Azure's current CDN offering.

- Profile: `cdn-livedoc`
- Endpoint: `livedoc-static-dzgga7fvb3fgcfbs.a01.azurefd.net`
- Origin: the storage account's static website address (`storelivdoc1234.z13.web.core.windows.net`)
- Caching: enabled

An **origin** is the place the CDN fetches the files from when it doesn't have them cached. Mine is the static website from section 3.2.

![CDN profile](screenshots/15-cdn-profile.PNG)
![Endpoint and origin](screenshots/16-cdn-endpoint-origin.PNG)

**One problem along the way.** After creation the endpoint showed Front Door's own "Page not found" screen, even after more than 15 minutes. The route settings looked fine (`/*`, HTTP and HTTPS, caching on), so the issue was inside the origin group. After checking and correcting the origin in `default-origin-group`, the endpoint started serving the form.

![CDN serving the site](screenshots/17-cdn-live-site.PNG)

To check that caching works, I requested the endpoint twice with `curl.exe -I` and looked at the `x-cache` header. A miss means the edge server had to fetch the file from storage, and a hit means it answered from its own copy.

![Cache check](screenshots/18-cdn-cache-hit.PNG)

### 3.6 Traffic Manager: DNS-level load balancing

**Traffic Manager** is a DNS service. It doesn't carry any web traffic itself. When someone looks up the site's name, it replies with the address of the best endpoint, and the browser then connects to that endpoint directly.

- Profile: `livedoc-tm-1234` (`livedoc-tm-1234.trafficmanager.net`)
- Routing method: **Performance**, which sends each visitor to the endpoint with the lowest network latency for them. This is the direct answer to "pages load slowly for global visitors".
- Health probe: HTTPS, port 443, path `/index.html`. The probe is how Traffic Manager notices that an endpoint is down and stops sending people to it.
- Endpoints: `wus2-endpoint` (`livedoc-wus-1234`) and `wus3-endpoint` (`livedoc-wus3-1234`), both Azure endpoints of type App Service

The lab solution suggests pointing Traffic Manager at the CDN endpoints. I pointed it at the web apps instead. Front Door already handles global routing for the static files, so Traffic Manager's job here is to balance the application itself between regions.

Both endpoints showed **Online**, and the site loads from the Traffic Manager name.

![Traffic Manager profile](screenshots/20-traffic-manager-profile.PNG)
![Endpoints online](screenshots/21-traffic-manager-endpoints-online.PNG)
![Live through Traffic Manager](screenshots/22-traffic-manager-live.PNG)

The browser showed "Not secure" when I opened the `trafficmanager.net` name over HTTPS. That is expected. Traffic Manager only does DNS, so the browser connects to a web app but asks for a certificate matching `trafficmanager.net`, while the app's certificate is for `azurewebsites.net`. A custom domain with its own certificate would remove the warning.

### 3.7 Azure DNS zone (custom domain, optional step)

I created a DNS zone `livedoc-demo.com` with a `www` **CNAME** record pointing to `livedoc-tm-1234.trafficmanager.net`. A CNAME says "this name is really that name", so `www.livedoc-demo.com` would resolve through Traffic Manager.

![DNS zone records](screenshots/23-dns-zone-records.PNG)

**Limitation.** `nslookup` against the zone's Azure name servers timed out and then reported a non-existent domain. I don't own `livedoc-demo.com`, so it isn't registered and the real DNS system has no delegation to Azure's name servers. The zone and record are configured correctly, but the name can't resolve from the internet. With a registered domain, I would point the registrar's name server records at the four Azure name servers shown on the zone.

### 3.8 VM connected to the file share (requirement 6)

I created a Windows Server VM `vm-livedoc-01` in East US with tags and boot diagnostics off, allowed RDP, HTTP and HTTPS inbound, and connected to it over RDP.

![VM overview](screenshots/24-vm-overview.PNG)
![RDP session](screenshots/25-vm-rdp-connected.PNG)

I mounted `teamshare` using the SMB path `\\storelivdoc1234.file.core.windows.net\teamshare`, with the storage account name as the user (`localhost\storelivdoc1234`) and the account key as the password.

**Problem and workaround.** The first attempt, using the portal's PowerShell script, left a stale `Z:` entry that showed as "Disconnected Network Drive" and could not be removed, so every retry on `Z:` failed with "local device name is already in use" or "password is incorrect". Credential Manager held no stored credentials, which showed the leftover was only a ghost mapping. I mapped the share as **Y:** through File Explorer's Map network drive with "Connect using different credentials", and it worked. The drive letter makes no difference to the requirement.

![Share mounted as Y:](screenshots/26-vm-share-mounted.PNG)
![Files visible on the mounted drive](screenshots/27-vm-share-files-visible.PNG)

I used the storage account key because it was the quickest route in a lab. The portal itself recommends identity-based access (Microsoft Entra) for anything real, because a key gives full control of the whole account.

---

## 4. Governance across development, testing and production (requirement 2a)

I didn't capture these screens before the sandbox session expired, so this section is my approach and not a record of what I clicked. I would set it up as follows.

**Separate environments.** One resource group per environment (for example `rg-livedoc-dev`, `rg-livedoc-test`, `rg-livedoc-prod`), and ideally one subscription each, grouped under a management group. A resource group is the unit that access control, policy, locks and cost tracking all attach to, so separating environments at that level keeps a mistake in dev from touching prod.

**Tags (enforced, not optional).** `env` (dev, test or prod), `owner` and `project` on every resource. In this project I applied them by hand. In a real setup I would enforce them with policy.

**Role-based access control (RBAC), least privilege.** Give people the smallest role that does the job, at the smallest scope:
- Developers: Contributor on the dev resource group only
- Testers: Contributor on test, Reader on dev
- Deployment pipeline or release owners: Website Contributor on the prod web apps
- Teammates using the file share: Storage File Data SMB Share Contributor on that share, using their own identity rather than the shared account key
- Auditors and managers: Reader

**Azure Policy.** Rules that apply automatically:
- Require the `env`, `owner` and `project` tags (deny creation without them)
- Allowed locations (only approved regions)
- Allowed VM sizes (stops expensive SKUs in dev and test)
- Require HTTPS on App Service, and deny public blob access
- Audit anything non-compliant

**Resource locks.** A `CanNotDelete` lock on the production resource group, so the live site can't be deleted by accident.

**Monitoring and logging.** Activity log for who changed what, and Azure Monitor alerts on the web apps and Traffic Manager endpoint health.

---

## 5. Billing lifecycle and cost management (requirement 2b)

Same note as section 4: this is the approach, not captured screens.

- **Separate tracking per environment.** Separate subscriptions give separate invoices. Within one subscription, the `env` and `project` tags let me split costs by environment and by application.
- **Cost analysis.** In Cost Management, group by tag (`env`, `project`) to see where money goes. This only works for spend after tags were applied, which is why I tagged everything at creation.
- **Budgets and alerts.** One budget per environment, with email alerts at around 50%, 80% and 100% of the amount, sent to the resource owner.
- **Reduce what's wasted.** Auto-shutdown schedules on dev and test VMs, and stopping or deleting resources when the work ends. I stopped the VM after testing in this project.
- **Right-sizing.** Review Azure Advisor recommendations regularly, and use reservations or savings plans only for steady production workloads.
- **Review rhythm.** A monthly cost review per environment owner, and exporting cost data on a schedule for finance.

---

## 6. Limitations and what I would change

- **Both web apps are in the western US** (West US 2 and West US 3), because the sandbox limits which regions are available. For genuinely global patients I would deploy to regions that match where they are, for example one in Europe and one in Asia. Performance routing in Traffic Manager only helps if the endpoints are spread out.
- **The form doesn't save anything.** Submit just moves to the thank-you page. A production system would need a backend and a database, with encryption, access control and compliance with whatever health-data rules apply (such as GDPR). Patient details should never be left in URLs, which is what the original unfixed form was doing.
- **The domain isn't real**, so the custom DNS name can't resolve from the internet (3.7).
- **Storage redundancy and tier.** The account was created with RA-GRS and the Cool access tier. Both cost more or behave differently than needed for a demo. For a production static site I would use Hot (Cool charges more for frequent reads) and choose redundancy based on the recovery needs.
- **Storage key authentication** for the file share should be replaced with identity-based access.
- **Governance and billing screens** weren't captured before the session ended, so those sections describe the approach.

---

## 7. Repository contents

```
index.html              default landing page (copy of appform.html, form action fixed)
appform.html            appointment form (form action fixed)
page.html               thank-you page
original-download/      app.js and package.json from the downloaded code, not deployed
screenshots/            numbered screenshots referenced above
README.md               this document
```# livedocapp
Deploying an online live doc application on Azure
