[README (1).md](https://github.com/user-attachments/files/27328503/README.1.md)
# jacobmrichard.github.io

Personal portfolio site for Jacob Richard — Mechatronics Engineer graduating May 2026.

**Live site:** [jacobmrichard.github.io](https://jacobmrichard.github.io)

---

## About

Built as a single-file static site (`index.html`) hosted on GitHub Pages. No frameworks, no build tools — just HTML, CSS, and vanilla JavaScript. All project data lives in a JSON array at the top of the file for easy editing.

## Featured Projects

- **VisionLink V1** — Real-time split-compute perception pipeline. Android phone + YOLOv8 laptop inference + custom CentroidIoU tracker + MCP live control via Claude
- **Humanoid Robot Teleoperation System** — Human-scale upper-body humanoid robot, 7 DOF per arm, CAN actuator network, distributed IMU sensing, custom KiCad PCB
- **SO-101 Leader-Follower Arm System** — Robotic manipulation teleoperation with LeRobot data collection
- **Custom Quadcopter Drone Builds** — Full UAV builds from component selection through flight tuning

## Tech Stack

| Layer | Details |
|---|---|
| Hosting | GitHub Pages |
| Frontend | HTML / CSS / Vanilla JS |
| Fonts | Space Mono + Syne (Google Fonts) |
| Video | YouTube embeds |
| Resume | PDF hosted in repo |

## How to Add a Project

Open `index.html` and find the `PROJECTS` array near the top of the `<script>` tag. Copy any existing project block and fill in your details:

```js
{
  layout: "featured",   // "featured" | "standard" | "small"
  tag: "Category · Subcategory",
  title: "Project Title",
  description: "What you built and why it matters.",
  media: { type: "video", url: "https://www.youtube.com/embed/VIDEO_ID" },
  // media: { type: "image", url: "images/photo.jpg" }
  // media: { type: "pdf",   url: "docs/report.pdf", label: "Report" }
  // media: { type: "none" }
  stack: ["Tech 1", "Tech 2", "Tech 3"],
  links: [
    { label: "↗ GitHub", url: "https://github.com/..." },
    { label: "▶ Demo",   url: "https://youtu.be/..." }
  ]
},
```

Commit and push — site updates automatically within ~60 seconds.

## Adding Media Files

- **Images** → upload to an `images/` folder in this repo, reference as `"images/filename.jpg"`
- **PDFs** → upload to a `docs/` folder, reference as `"docs/filename.pdf"`
- **Videos** → upload to YouTube (can be unlisted), embed via YouTube URL

## Contact

- Email: jakemrichard1@gmail.com
- LinkedIn: [linkedin.com/in/jakemrichard](https://linkedin.com/in/jakemrichard)
- GitHub: [github.com/JacobMRichard](https://github.com/JacobMRichard)
