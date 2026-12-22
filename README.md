# opencode-class-agents

I use a separate OpenCode agent for each class. The agent file tells it which textbook to read and which Canvas course to check. When I ask what's due this week, the Node.js helper looks up the assignments for that course.

If you'd prefer to download the readings once and search them offline, use [canvas-reader](https://github.com/DTA-Projects/canvas-reader). This project makes live requests to Canvas.

## Set up your first class

1. [Install the configuration](docs/SETUP.md). It goes in your global OpenCode folder, so check for existing settings first.
2. [Connect to Canvas](docs/credentials.md) and run `node canvas.mjs courses` from the `canvas` folder.
3. Copy [the agent template](agents/template.md) to `agents/calculus.md` or another name you'll recognize. Replace `<COURSE_ID>` with the ID from step 2 and enter the path to your textbook.
4. Restart OpenCode, select the agent and ask for the next assignment. Compare its answer with the due date in Canvas.

Start with one course. If the agent returns the wrong assignments, check the ID before changing the prompt. Two sections can have nearly identical names.

## Canvas helper

Run these commands from `~/.config/opencode/canvas`. Replace `12345` with your course ID, `week-1` with a page slug and `67890` with a file ID.

```sh
node canvas.mjs whoami
node canvas.mjs courses
node canvas.mjs frontpage 12345
node canvas.mjs modules 12345
node canvas.mjs pages 12345
node canvas.mjs page 12345 week-1
node canvas.mjs assignments 12345
node canvas.mjs files 12345
node canvas.mjs download 12345 67890
```

The helper follows paginated results and converts page HTML to text. If it fails outside OpenCode too, check [your credentials](docs/credentials.md).

## Working on more than one computer

I added [manual sync](docs/SETUP.md#sync-between-computers) because I kept editing the same agent files on different machines. The PowerShell script can push changes from both the configuration folder and a separate study notes repository. Review both before using it. Keep credentials and textbooks out of Git.

## Contributors

Maintained by [@DTA-Projects](https://github.com/DTA-Projects). I developed the helper with OpenCode and tested it one course at a time. Pagination, HTML cleanup and expired sessions were the first problems I ran into.

## License

Original software, including scripts, configuration, agent instructions and command templates, is licensed under [GNU GPLv3](LICENSE) (`GPL-3.0-only`).

Original documentation, including this README, guides and diagrams, is licensed under [CC BY-SA 4.0](LICENSE-DOCS). Credit [DTA-Projects](https://github.com/DTA-Projects/opencode-class-agents), link to the license, indicate changes and share adaptations under the same or a compatible license.

Third-party materials retain their own terms. Earlier versions distributed under the [MIT license](https://github.com/DTA-Projects/opencode-class-agents/blob/f6f165064ca67e64c2a9cfb46768186edbb97d1e/LICENSE) retain those terms.
