---
title: "Hosting Policy"
aliases: ["/services/hosting/coup/"]
---

## Services

In order to support [our mission](/about), the Oregon State University Open Source Lab provides hosting services for the
Open Source Community. These services include:

- Managed/unmanaged hosting – anything from a website, to a virtual machine, to dedicated hardware.
- FTP mirroring from our national mirror network.
- Various other services such as email relay, DNS, database servers, object storage, backups and monitoring. See our
  [services page](/services/hosting/details) for more information.

## Conditions of Use Policy

All use of Oregon State University Open Source Lab (OSUOSL) computing and network resources must meet the conditions set
forth in the
[OSU Acceptable Use Policy for Computing Resources](https://policy.oregonstate.edu/UPSM/08-005_acceptable_use_computing_resources).

When granted use of a computing resource at OSUOSL, it is expected that the resource will only be used for the specific
use or project that was represented when use of the resource was granted. If the scope or purpose of the project changes
at any time, you must contact OSUOSL immediately to inform us of such a change.

OSUOSL reserves the right to disable accounts, disconnect systems and/or discontinue hosting for any reason at any time.

## Potential Hosted Projects

Our hosting services are limited to open source projects and related community sites. Projects must be released under
a license approved by the Open Source Initiative (OSI), which maintains a list of approved licenses on its website:
<https://opensource.org/licenses>.

We provide hosting for various types of projects. Some are software/code-based projects such as Linux distributions,
software programs, etc., while others are more community/communication-based projects such as IRC servers,
forum/community sites dedicated to open source, etc.

We typically try not to provide hosting for smaller projects which could be hosted at other “free” hosting services such
as GitHub. We do not have the infrastructure set up to provide hosting to thousands of smaller projects, but would
prefer to focus our efforts on hosting those projects that have grown too large to fit on free hosting services but
cannot (yet) afford to pay for hosting at a hosting company.

We decide on hosting requests by looking at many factors. One of the main things we look for in a project/site is that
it shows a current or potential significant positive impact to the open source community. This is, of course, highly
subjective, but we will do our best to look at all incoming hosting requests on an individual basis to decide if we
think this condition is met. For development-based projects we also feel that it is important to have an active
development community, which is usually characterized by both the number of developers and the frequency of code updates
and/or releases. For community-based projects, an active, helpful user community is important.

We will periodically monitor our hosted projects to ensure that they continue to meet the requirements listed above. If
a project becomes inactive or changes its purpose, we may discontinue hosting. All hosted projects must abide by our
[Conditions of Use Policy](/services/hosting/policy).

## Maintenance and Reboots

Linux kernel security updates only take effect when a server reboots, so we reboot the servers we manage once a month.
We skip servers that already run their newest kernel.

### Monthly Windows

The monthly reboots happen in the week of the month's second Wednesday. All times are Pacific.

- **Monday, 9:00 AM – 1:00 PM:** our storage clusters, internal servers, CI runners and shared shell servers, plus the
  backup half of each redundant pair, such as our DNS servers and mail relays. Hosted services normally stay up, though
  CI jobs may wait a few minutes for a runner, so we don't announce this day.
- **Wednesday, 10:00 AM – 2:00 PM:** our FTP mirrors and public services, the VMs we manage for projects, the other half
  of each redundant pair, and the servers behind our ppc64le OpenStack cluster.
- **Thursday, 10:00 AM – 2:00 PM:** our Ganeti and database servers, and the servers behind our x86_64 and aarch64
  OpenStack clusters.

Most services are down once, for a few minutes. We move VMs to another server without a restart where we can. VMs on
OpenStack servers with local disks, and on some of our aarch64 servers, restart once instead, usually for about 10
minutes and for up to 25.

CI runners and shared shell servers normally reboot again on the Monday morning two weeks later. If the university is
closed or our staff is away during the week of the second Wednesday, all three days move to the following week.

### How We Announce Reboots

We post the Wednesday and Thursday windows on our [status page](https://status.osuosl.org/) about a week ahead.
Subscribe there to get the notices and reminders by email. We don't email projects individually about the monthly
windows, so please make sure the services on your VMs start on their own at boot.

If we move a window or add an urgent one, we also email our hosting mailing list.

### Urgent Security Fixes

We don't wait for the monthly windows when a kernel flaw puts some of our servers at risk and either of these is true:

- It is known to be exploited, for example it is in CISA's
  [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).
- Exploit code for it is public and it affects servers that run other people's code, such as CI runners and shared
  shell servers.

We aim to reboot those servers within seven days of the fix being available, or by CISA's due date if that is sooner.
These reboots can come with less than a week's notice. All other kernel fixes wait for the next monthly window.

### Systems You Manage

Our reboots don't update the kernel inside VMs or co-located servers that you manage yourself. Please install your
distribution's kernel updates and reboot those systems on your own schedule.

## Funding Model

We are able to provide hosting services thanks to the donations we receive from individuals and companies around the
world. Without these donations, we would not be able to provide this valuable service to the open source community. For
more information on how to support the OSL, please visit our [Donate page](/donate).
