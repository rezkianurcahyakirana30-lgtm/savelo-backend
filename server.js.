const express = require("express");
const cors = require("cors");
const { execFile } = require("child_process");

const app = express();

app.use(cors());
app.use(express.json());

const PORT = process.env.PORT || 3000;

app.get("/", (req, res) => {
  res.json({
    name: "SAVELO Backend",
    status: "online"
  });
});

app.get("/health", (req, res) => {
  res.json({ status: "OK" });
});

app.post("/", (req, res) => {
  const { url } = req.body;

  if (!url) {
    return res.status(400).json({
      error: "URL video belum diisi"
    });
  }

  let parsed;

  try {
    parsed = new URL(url);
  } catch {
    return res.status(400).json({
      error: "URL tidak valid"
    });
  }

  const allowed = [
    "tiktok.com",
    "instagram.com",
    "pinterest.com",
    "youtube.com",
    "youtu.be",
    "facebook.com",
    "fb.watch",
    "twitter.com",
    "x.com"
  ];

  const host = parsed.hostname.toLowerCase();

  if (!allowed.some(domain =>
    host === domain || host.endsWith("." + domain)
  )) {
    return res.status(400).json({
      error: "Platform belum didukung"
    });
  }

  execFile(
    "yt-dlp",
    [
      "--get-url",
      "--no-playlist",
      "-f",
      "best[ext=mp4]/best",
      url
    ],
    { timeout: 60000 },
    (error, stdout) => {
      if (error || !stdout.trim()) {
        return res.status(500).json({
          error: "Video gagal diproses. Coba URL publik lain."
        });
      }

      res.json({
        downloadUrl: stdout.trim().split("\n")[0]
      });
    }
  );
});

app.listen(PORT, () => {
  console.log(`SAVELO berjalan di port ${PORT}`);
});