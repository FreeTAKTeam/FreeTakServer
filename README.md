# FreeTAKServer [![Downloads](https://pepy.tech/badge/freetakserver)](https://pepy.tech/project/freetakserver) ![PyPI](https://img.shields.io/pypi/v/FreeTAKServer) ![GitHub release (latest by date)](https://img.shields.io/github/v/release/FreeTAKTeam/FreeTakServer)

> [!WARNING]
> **Maintainer notice (December 26, 2026): Python FTS status and future Rust rewrite**
>
> I want to clarify the current status of FreeTAKServer and its future direction.
>
> I no longer have the capacity or intention to maintain the existing Python implementation. It should therefore be regarded as legacy software. Users should not assume that the current releases will receive security patches, dependency updates, or other maintenance from me, and should assess the risks of continuing to operate them, particularly on Internet-facing systems.
>
> My long-term intention is to rewrite FreeTAKServer in Rust. This is a future direction, not an active release commitment, and I am not announcing a delivery date.
>
> My main development effort today is [R3AKT](https://freetakteam.github.io/R3AKT/), which aims to be the spiritual successor of FTS, building on its original vision with expanded capabilities.
>
> Thank you to everyone who has contributed to FTS, used it, and taken the time to report issues over the years.
>
> See [maintainer notice #757](https://github.com/FreeTAKTeam/FreeTakServer/issues/757).

<img src="https://user-images.githubusercontent.com/60719165/226138056-a2b1076c-fd4c-4488-b330-55e57f9ecc78.png" alt="the Parrot is not dead" width="300" height="300">


Welcome to the FreeTakServer (FTS) git repository.

FTS is a Python3 implementation of a TAK Server for devices like [ATAK](https://play.google.com/store/apps/details?id=com.atakmap.app.civ), [WinTAK](https://1drv.ms/u/s!AtMVrrXVTu4YgSanKtSHIslxfRu5?e=ftVio7), and ITAK, it is cross-platform and runs from a multi node installation on AWS down to the Android edition.
It's free and open source (released under the [Eclipse Public License](https://www.eclipse.org/legal/epl-2.0/)).

- [Use Cases](#use-cases)
- [Documentation](#documentation)
- [Requirements](#requirements)
- [Community](#community)
- [Project Status](#project-status)
  - [Public instance](#public-instance)
  - [Tell us what you think](#tell-us-what-you-think)
- [Project Structure](#project-structure)
- [Architecture](#architecture)
- [Donate](#donate)
- [Open Source Notes](#open-source-notes)

![FTS UI 1.8](https://user-images.githubusercontent.com/60719165/118400921-0731e180-b63a-11eb-976e-c38ee052a013.png)

## Use Cases

FTS allows you to connect ATAK clients to share geo information, to chat with all the connected clients, exchange files and more.
It intends to support all the major use cases of the original TAK server.

- Web administration
- Federation Service (Connecting two or more FTS instances)
- Data Package upload, share with all connected users and retrieval
- Image transfer and storage
- COT recording in a database
- Execution of common task list (_using the ExCheck plugin for WinTAK; ATAK plugin only available to users with takmaps.com access_)
- SSL Encryption
- KML generation
- Command Line Interface
- [Extensive REST API](https://freetakteam.github.io/FreeTAKServer-User-Docs/API/REST_API_Doc/) for integrations and extensions
![some use cases](https://user-images.githubusercontent.com/60719165/193834333-ea041722-e3ea-46f9-9eb6-7417c19807ea.png)

## Documentation

For documentation on installation and usage visit our [FreeTAKServer Documentation page](https://freetakteam.github.io/FreeTAKServer-User-Docs/)

## Requirements

- Python 3.11
- Dependencies:
  - `flask`
  - `lxml`
  - `pathlib`
  - `tabulate`
  - `sqlalchemy`
  - `setuptools`
  - `Flask-SQLAlchemy`

## Community

Issues can still be [reported](https://github.com/FreeTAKTeam/FreeTakServer/issues), but the Python implementation is legacy and maintenance is not assured. Please use [GitHub's private vulnerability reporting](https://github.com/FreeTAKTeam/FreeTakServer/security/advisories) for security reports.
To discuss with the ATAK community you may use:

- The [official FreeTakServer Discord](https://discord.gg/VSukyY5wfD)
- The [public ATAK Discord Server](https://discordapp.com/invite/XEPyhHA)
- The [subreddit](https://www.reddit.com/r/ATAK/)

## Project Status

The Python implementation is legacy software and is no longer actively maintained by the original maintainer. The [historical roadmap #25](https://github.com/FreeTAKTeam/FreeTakServer/issues/25) records earlier plans; see the maintenance notice above for the future direction.
Also subscribe to this feed to be automatically informed about PIP new versions:
<https://pypi.org/rss/project/freetakserver/releases.xml>

### Public instance

Historical public-instance information follows; current availability and maintenance are not assured.
the IP address is TCP: `137.184.101.250:8087`

- download the configuration [here](https://drive.google.com/file/d/1IK1LfPN13EWikHaMyOuDDwIerNGz-Wli/view?usp=sharing)
- use the Import manager in ATAK to import the configuration
- [more details](https://freetakteam.github.io/FreeTAKServer-User-Docs/Usage/Connecting_ATAK/)

### Tell us what you think

To discuss with the developer team:

- Join the FreeTakServer Discord
  <https://discord.gg/VSukyY5wfD>

## Project Structure

- [FreeTakServer](./FreeTAKServer/)
  - **Controllers**: Contains FTS business Logic
  - **Models**: Contains all the FTS object model
  - **Views**: contains the access to FTS

## Architecture

TAKFreeServer uses a MVC pattern, the concept of a [COT (Cursor On Target)](https://freetakteam.github.io/FreeTAKServer-User-Docs/About/architecture/cot_domain/) is described in a set of Domain classes, generated from the UML model using a Model Driven Architecture approach.

## Donate

FTS was developed as an open and free solution through volunteer effort. Historically, contributors have invested their own time and money to:

- Maintain a Public server and a test server
- Invest in different technologies for R&D

If you feel that FTS is useful to you and you can donate in those challenging times please consider contributing here:
[DONATE](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=brothercorvo%40gmail.com&item_name=FreeTAKServer+R%26D&currency_code=CAD&source=url)

You can also support the project by buying one of our [t-shirts](http://tee.pub/lic/elARpZYCmaw).

**_NOTE_**:

> Not a big fan of Paypal, but that is the easiest way I found for an initial attempt. We may go to some more ethical system in future.
> Finally you can help the project by spamming FTS information, starring our repositories in github and Pip and upvoting us.

[![Star History Chart](https://api.star-history.com/svg?repos=FreeTAKTeam/FreeTakServer,tkuester/taky,TAK-Product-Center/Server&type=Date)](https://star-history.com/#FreeTAKTeam/FreeTakServer&tkuester/taky&TAK-Product-Center/Server&Date)

## Open Source Notes

FTS was made possible by the following Open Source projects.
We'd like to thank the following individuals and organizations for providing crucial support and making FTS possible.

- [flask](https://flask.palletsprojects.com/en/2.0.x/)
- [lxml](https://lxml.de/)
- [pathlib](https://pathlib.readthedocs.io/en/pep428/)
- [tabulate](https://pypi.org/project/tabulate/)
- [sqlalchemy](https://www.sqlalchemy.org/)
- [setuptools](https://pypi.org/project/setuptools/)
- [eventlet](https://eventlet.net/)
- [random_word](https://pypi.org/project/Random-Word/)
- [Pip](https://pypi.org/project/pip/)
- [Bootstrap4](https://getbootstrap.com/)
- [pyopenssl](https://pypi.org/project/pyOpenSSL/)
- [Flask Dashboard Black by AppSeed](https://github.com/app-generator/flask-black-dashboard)
