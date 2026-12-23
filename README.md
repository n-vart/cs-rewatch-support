# CS Rewatch for iPhone

[Support](#support) · [Privacy Policy](#privacy-policy) · [Credits](#credits)

CS Rewatch by n-vart lets you review Counter-Strike 2 matches on a 2D map, compare player routes and practice decisions. It requires iOS 17 or later.

## Support

Email [n-vart@bk.ru](mailto:n-vart@bk.ru) for help or privacy questions. For a bug report, include your iPhone model, iOS version, the steps you took and any error message. Please leave out recordings, private download links and player details.

### Can I try it without a recording?

Yes. Open **Analysis → Mirage practice** to compare two rounds, or try the **Daily challenge** in **Training**. Both work offline.

### How do I add a match?

In **Library**, tap **Add demo** and choose a source.

- **From Files → Browse Files** opens a CS2 `.dem` file or a compatible replay `.json` file.
- **From link** accepts a direct link to a demo or a gzip, bzip2, ZIP or RAR archive containing a demo. Tap **Download and import**. Use only files you have permission to access.

Tap **Watch demo** after import. Saved replays work offline.

### Why did the import fail?

Check that the link downloads a file directly and that your iPhone has free storage. The limit is 1 GiB per download or demo and 64 MiB for replay JSON. Password-protected and multipart archives are unsupported. Some game versions, maps and recordings are incompatible. A grid may appear when a map floor has no drawing.

## Privacy Policy

Last updated December 23, 2026

The developer does not collect data through CS Rewatch. The app has no accounts, ads, analytics or tracking. It processes replays on your iPhone and does not upload them to the developer.

### Local storage and deletion

The app saves file names, replay data, player names and identifiers, analysis results, preferences and training history on your iPhone. A selected Steam ID can help identify the same player across matches.

To remove a saved match, swipe left in **Library**, tap **Delete** and confirm **Delete replay**. This removes the local replay and its associated training attempts. Your original file, preferences shared across matches and other practice history remain. Deleting the app removes its local data. Manage files and device backups separately with your storage provider.

### Files and downloads

If you select a cloud file in Files, your provider may download it. When you tap **Download and import**, your iPhone contacts the server in your link and may follow redirects. Each server can receive your IP address, the requested path and query parameters. Its own privacy policy applies. The downloader uses a temporary session without cookies or saved credentials. Prefer trusted HTTPS links. With HTTP, others on the network may read or alter the request and file.

### Email and website

If you email support, the developer uses your address and message to help you. Correspondence may remain in the support mailbox. To request access, correction or deletion, email [n-vart@bk.ru](mailto:n-vart@bk.ru). The developer cannot access your local library remotely.

GitHub hosts this page and may log your IP address when you visit. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Credits

Minimaps by [setpos.gg](https://setpos.gg), used unchanged under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The Mirage practice rounds use anonymized match data derived from a test recording in [LaihoE/demoparser](https://github.com/LaihoE/demoparser). The app includes the project's MIT notice and license notices for the native parser, Rust dependencies and libarchive.

Counter-Strike 2 is a trademark of Valve Corporation. CS Rewatch is an independent app. Valve does not sponsor or endorse it.
