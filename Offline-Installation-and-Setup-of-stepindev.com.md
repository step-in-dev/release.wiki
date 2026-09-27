## Editions

The offline version is available in two editions:

1. **step-in-dev-[version]-win-x64.zip** – the current version. It must be installed and run on every computer.
   **StepInDev Next** is an experimental version of the same edition. It starts faster and uses less disk space and less RAM.
   - **step-in-dev-[version]-win-x64.next.zip** – a Windows version
   - **step-in-dev-[version]-linux-x64.next.zip** – a Linux version
2. **step-in-dev-[version]-win-x64.self-hosted.zip** – only needs to be installed on a single computer; all other computers can access it through a web browser.

## General Information

After downloading either edition, open the file's **Properties** and **unblock** the archive. Otherwise, Microsoft Defender SmartScreen may warn that the application is unrecognized.

<img width="366" height="511" alt="image" src="https://github.com/user-attachments/assets/d5a29cf6-38db-470d-9643-b55f56dec2b1" />

Extract each archive to a folder that is writable by the user who will run the application.

## Notes for the non-self-hosted Edition

The `input()` function is not supported on pages that use the `p5` module.

Adding the folder containing the extracted application to your antivirus exclusions can significantly improve startup time. If the application launches very slowly, consider using this option.

## Notes for StepInDev Next

StepInDev Next is an experimental version of the edition that must be installed and run on every computer. It starts faster and uses less disk space and less RAM.

- **step-in-dev-[version]-win-x64.next.zip** – a Windows version. Executable file: `StepInDev.exe`
- **step-in-dev-[version]-linux-x64.next.zip** – a Linux version. Executable file: `StepInDev` in the root of the archive

The program depends on WebView2 on Windows and on libwebkit2gtk-4.1 on Linux. If the program does not start, install the missing dependency.

- Windows: Microsoft Edge WebView2 Runtime. Download: https://go.microsoft.com/fwlink/p/?LinkId=2124703
- Linux: the `libwebkit2gtk-4.1-0` package

## Notes for the self-hosted Edition

The graphical interface allows you to:

1. Disable copying commands from the built-in documentation.
2. Disable copying problem statements.
3. Prevent users from pasting any text from outside the application into the text editor on the application's pages.

<img width="808" height="636" alt="image" src="https://github.com/user-attachments/assets/9587648d-bad9-43b6-81a8-82056f7f422c" />

After starting the application, one or more addresses will be displayed. These are the addresses that users on your local network can use to access the application through a web browser. You can copy any of these addresses to the clipboard or open it directly in a browser on the local computer.

<img width="806" height="632" alt="image" src="https://github.com/user-attachments/assets/841d480e-05b3-463b-b401-22a0f7ddb0e7" />

If Windows Firewall notifies you that it has blocked the application's network access, allow the application through the firewall on both private and public networks.

<img width="532" height="385" alt="image" src="https://github.com/user-attachments/assets/3b71502f-5e7d-46e0-8748-02101db9fc8b" />

## Notes for the self-hosted Edition on Linux
Executable file: `stepindev` in the root of the archive.

If the machine has no graphical interface, you can start the console web server directly:

1. Go to the `bin` folder in the extracted archive
2. Start the `SidApi` application, setting the correct value of the `ASPNETCORE_ENVIRONMENT` environment variable and the required port. Full startup command: `ASPNETCORE_ENVIRONMENT=SelfHosted ./SidApi --urls "http://[::]:4283"`
3. The website will be available via the machine’s IP address on the selected port. For example: http://192.168.1.147:4283/

Make sure your firewall allows access to the machine on the selected port.

Tested on Linux Mint 22.3; the console web server was additionally tested on Ubuntu Server 24.04.

## Troubleshooting

### Launching the application again does nothing

This applies to the current archive **step-in-dev-[version]-win-x64.zip**. That version starts two programs:

- `StepInDev.exe` – the graphical interface
- `SidApi.exe` – data access

Normally, closing the interface also closes `SidApi.exe`. If the interface crashes, `SidApi.exe` may stay in memory. In that case, launching the application again will do nothing.

End all copies of `StepInDev.exe` and `SidApi.exe` in Task Manager, or restart the computer.

### The offline version does not work when a system proxy is enabled

If a system proxy is enabled on the computer and it also applies to local addresses, the offline version may stop working. Disable the proxy, or exclude local addresses from it.

### The self-hosted edition is not reachable on the network (Windows)

If other computers on the local network cannot open the site, you can configure Windows Firewall from the application: **Settings** -> **Configure Windows firewall**.
