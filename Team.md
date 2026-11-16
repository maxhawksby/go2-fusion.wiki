# Team

Welcome to the Team hub: this is where you meet the five people building Oak, see where we are headed, and learn why things are the way they are.

Part of: [Oak](Home)

## Who works on Oak

Oak is built by **Team 48**, a five-student senior design team: Luis, Adib, Noah, Jeth and Max.

Who owns which part of the goal is on the [Roadmap](Roadmap) under "Who owns what". What each person is doing right now is their open GitHub issues and pull requests, not a list on this page.

More detail on each person, and how to reach them, is on [People](People).

## How we decide direction

- The team's goal and current milestone are on the [Roadmap](Roadmap).
- Big choices, and why we made them, are written down in [Decisions](Decisions).
- Each person picks up a focus area and works on their own branch. Team members post weekly updates; the "Who's on it" sections across this wiki come from those.
- TODO(Max): who has the final say on direction (the whole team, a team lead, or a course advisor), and when the team meets.

## How we work together

- **Branches are your sandbox.** Push whatever you like to your own branch; no review needed.
- **Merging into `master`** needs a GitHub pull request with green automatic checks. Nobody pushes to `master` directly.
- **Review follows the risk.** The `review-gate` check reads the files a pull request changes and labels it. `tier:high` is Oak's software (`src/`, `docker/`, `host_tools/`, the build check) and needs one teammate's approval on the latest commit, even when it is confirmed working on Oak. `tier:medium` is team tooling, CI and agent rules and needs one approval, or Max merges it. `tier:low` is wiki pages, guides and images and merges by itself once the checks pass.
- **Tasks live as GitHub issues**, labelled `wiki:<page>` (for example `wiki:maps-nav`). Take one by assigning it to yourself.
- **Keep the wiki true.** If you change a program's code, update its wiki page in the same pull request. A check fails otherwise.
- **Test without the robot first.** There is one Oak, and it accepts one connection at a time.
- **Never commit keys, passwords, or lab Wi-Fi details.** Ask a teammate for access details privately.

The same rules are written for humans in `CONTRIBUTING.md` and for AI coding agents in `AGENTS.md`.

## The pages, in reading order

1. [People](People): one section per teammate: focus, current work, and the pages to ask them about.
2. [Roadmap](Roadmap): the big vision, the milestone we are on, and what comes next.
3. [Decisions](Decisions): how two codebases were fused into this repo, and every key choice since.

## How Team connects to the other hubs

Every hub has a "Who's on it" section that points back here.

- [Maps & Nav](Maps-and-navigation) is where the current milestone (Oak maps a room by itself) lives.
- [Brains](Brains) is where the biggest change of direction happened: the agent moved to a free local model.
- [Senses](Senses) holds Max's object memory work.
- [Lab setup](Lab-setup) holds the [Test log](Test-log), whose open issues feed the roadmap.
- [Driving](Driving) explains the drive referee that several [Decisions](Decisions) were about.

## Thanks

Oak stands on other people's work: the open-source [go2_ros2_sdk](https://github.com/abizovnuralem/go2_ros2_sdk) by @abizovnuralem and its contributors, and Riley Francis's [ROS2-LLM-Nav](https://github.com/RileyFrancis/ROS2-LLM-Nav), which brought the YOLO detector, object navigation, the first LLM agent and the speech-to-text tool. See [People](People).

<!-- sources: team updates week of 2026-10-18 (contract); AGENTS.md (Git, Wiki, design rules); README.md "Team and how we work"; origin/feat/desktop-app-prototype index.html title "Oak Control | UConn Team 48"; docs/FUSION.md; README.md credits -->

---

_Edit this page in the repo: <https://github.com/maxhawksby/go2-fusion/blob/master/docs/wiki/team.md>_
