# solution-architecture-gallery

Diagrams of common business system designs: client portal, single sign-on, access control, email automation, audit logging and an access gate pattern.

**Who this is for:** project managers, sponsors and team leads who need to understand, question or sign off a system design. You do not need to be an engineer. Each design has a diagram, a plain-English explanation, the main risks and the trade-offs.

## How to read an architecture diagram

An architecture diagram is a map of how a system fits together. Each **box** is a part: a person, a program, a store of information or an outside service. Each **arrow** is something passing between two parts, such as a request or a message, and it points the way the information travels. Colour tells you the kind of part (the key is at the bottom of every diagram). To read one, find where the action starts, usually a person, follow the arrows in order, and ask at each box: what does this part do, and what happens if it fails? The numbered labels on some diagrams give the order of steps.

## Gallery

| Design | What it shows |
|---|---|
| [<img src="diagrams/client-portal.png" width="280" alt="Client portal diagram">](designs/client-portal.md) | **[Client portal](designs/client-portal.md)**: clients and staff reach the same records through separate front doors, with one set of rules behind both |
| [<img src="diagrams/sso-handoff.png" width="280" alt="Single sign-on handoff diagram">](designs/sso-handoff.md) | **[Single sign-on handoff](designs/sso-handoff.md)**: a signed-in visitor moves to a second site without typing a password again |
| [<img src="diagrams/role-based-access.png" width="280" alt="Role-based access diagram">](designs/role-based-access.md) | **[Role-based access](designs/role-based-access.md)**: people get a role, and the role decides what they may do |
| [<img src="diagrams/email-automation.png" width="280" alt="Email automation diagram">](designs/email-automation.md) | **[Email automation](designs/email-automation.md)**: events create messages, rules choose recipients, at launch a person approves outward mail |
| [<img src="diagrams/audit-logging.png" width="280" alt="Audit logging diagram">](designs/audit-logging.md) | **[Audit logging](designs/audit-logging.md)**: every important action leaves an entry that cannot be edited later |
| [<img src="diagrams/access-gate-pattern.png" width="280" alt="Access gate pattern diagram">](designs/access-gate-pattern.md) | **[Access gate pattern](designs/access-gate-pattern.md)**: a private page whose real content is never served readable without the password (pattern only) |

## Decision records

[docs/decisions](docs/decisions/README.md) holds five short notes explaining why the main design choices were made, in the same format a project would use.

## Diagram sources and how to edit them

Each diagram is described by a small file in [diagrams/src](diagrams/src), listing boxes and arrows with their positions. The pictures in [diagrams](diagrams) (SVG and PNG) are built from those files, so edit the source, never the picture.

1. Open a file such as `diagrams/src/audit-logging.json`. Each box has a name, a kind (`person`, `app`, `data`, `control` or `external`), a position `x` and `y`, and a size `w` and `h`. Each arrow names the box it starts from and the box it points to, with an optional label.
2. Change a label, move a box by changing its numbers, or add a box and an arrow.
3. Rebuild and check:

```
python3 tools/build_diagrams.py build
python3 tools/build_diagrams.py check
```

The look (colours, fonts, panel frame) comes from [diagrams/theme.json](diagrams/theme.json). Delete that file to draw the plain white version.

`build` needs Python 3 and Google Chrome or Chromium (it renders the PNG in the background without opening a window, and looks for the browser in the usual places; set the `CHROME` environment variable to point at another one). `check` also needs the Pillow library. It confirms that no box overlaps another, no arrows cross, no label sits on a box or line, and that each box's colour appears in the finished picture. It cannot judge whether a diagram is easy to read, so look at the pictures as well.

## What is deliberately not here

These are generic designs drawn for explanation. They contain no real addresses, accounts, keys, settings or access policies, and they describe patterns, not any one organization's system.

## About the data

All example content in this repo is made up or generic. Nothing here comes from a real client, employer or person.

## Contact

Shohn Page, shohn.projectmanager@gmail.com

## License

MIT. See [LICENSE](LICENSE).
