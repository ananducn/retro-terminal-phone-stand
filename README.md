# Make a retro terminal phone stand in Claude 3D Builds

Follow the build from the Code with Anandu reel, from the first prompt to an STL you can open in a 3D viewer.

## 1. Set up Claude

Open Claude on the web or in Claude Desktop and start a new chat. Select **Opus 5.6** to match the reel. Claude offers 3D Builds in beta on Pro, Max, and Ultra. Under **Settings → Capabilities**, enable **Create and edit files**. Some layouts call this **Cloud code execution and file creation**. [Claude 3D Builds setup](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds)

## 2. Paste this prompt

```text
Use Claude 3D Builds to design a desktop phone stand styled like a tiny retro computer terminal.

Make it one solid piece with a wide, flat base and softly rounded corners. Keep it within 100 mm wide × 100 mm deep × 110 mm tall.

Design the cradle for a phone up to 85 mm wide and 14 mm thick with its case. Leave at least 17 mm of usable space between the backrest and the front retaining lip. Tilt the backrest 15 degrees back from vertical.

Add a centered, open-front charging notch at least 20 mm wide so the cable can plug in while the phone is sitting in the stand.

Give the stand a chunky terminal silhouette. Emboss a large >_ symbol on one side where it will still be visible with a phone in place. Add three shallow vent grooves on the opposite side.

Show the finished stand in the interactive 3D Builds viewer at a three-quarter angle where the cradle, charging notch, and >_ symbol are all visible. Export the stand by itself as an STL.
```

## 3. Inspect the model

Open the 3D Builds artifact when it appears. Rotate it to check the front charging notch, the cradle, and both sides. Look for the terminal symbol on one side and the vent grooves on the other.

## 4. Check the fit and refine it

Use **Measure** in the artifact to check the usable cradle gap and the width of the charging notch. Compare them with your phone in its case and the widest part of your charging plug. If the plug needs more room, try this follow-up. [Claude’s inspection and editing tools](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds)

> Widen the open-front charging notch to 24 mm and show me the updated front view.

## 5. Export the stand

Choose **Share → Export → STL** in the artifact. Open that file in a 3D viewer to inspect the exported shape. This is the same file format used to render the turntable in the reel. [Claude export instructions](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds)

## Optional printing step

Open **Build it**, choose your printer, download the **3MF**, and preview it in your slicer. Check the fit and slicing settings before printing. [Claude 3D printing workflow](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds)
