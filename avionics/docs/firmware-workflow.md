# STM32 firmware workflow

Use the same Git, build and debug steps for each board. Pick the project and debug connection that match your hardware.

| Target | CubeIDE project folder | Debug connection |
| --- | --- | --- |
| NUCLEO-H533RE breakout tests | `avionics/bench-tests/STM32CubeIDE` | Nucleo ST-LINK USB port |
| NUCLEO-H5E5ZJ flight firmware | `avionics/flight-computer` | Nucleo ST-LINK USB port |
| Custom STM32H5E5 PCB | PCB firmware project when added | External ST-LINK over SWD |

## Start a branch

If you need a local copy, clone the team repo and enter it. In an existing clone, start from its root.

```powershell
git clone https://github.com/SEDS-UCF/Project-Neptune.git
cd Project-Neptune
```

Check your branch and local edits before starting. `--branch` is a flag that tells Git to show the current branch.

```powershell
git status --short --branch
git fetch origin
```

Start from the team's `master` when it contains your target. Replace `imu-test` with a short name for your change.

```powershell
git switch --no-track -c imu-test origin/master
```

If you're resuming an existing branch, switch to it with `git switch imu-test`, using its actual name. If it already tracks a remote branch, update it with `git pull --ff-only`.

## Import and build in CubeIDE

1. Open **File > Import > General > Existing Projects into Workspace**. Choose the target project folder from the table. Leave **Copy projects into workspace** unchecked so CubeIDE edits the files in your Git checkout. [STM32CubeIDE user guide](https://www.st.com/resource/en/user_manual/um2609-stm32cubeide-user-guide-stmicroelectronics.pdf)
2. Right-click the project in **Project Explorer** and select **Build Configurations > Set Active > Debug**. Choose **Build Project** and check the **Console** for errors. A successful build creates an `.elf`, the firmware file the debugger loads.
3. Build after small changes. If the build fails, start with the first error in the Console. To rebuild from scratch, use **Project > Clean** and build again. Before review, switch to **Release** and build that configuration too.

## Debug and test on the bench

1. Connect the Nucleo through its ST-LINK USB port. For the custom PCB, check the power rails and SWD pinout, use the board's specified supply, and connect an external ST-LINK with ground and target voltage reference. Check the PCB project's `.ioc` against the board's MCU, pin map and clock sources. [ST-LINK probe guide](https://www.st.com/resource/en/user_manual/um2910-stlinkv3minie-debuggerprogrammer-tiny-probe-for-stm32-microcontrollers-stmicroelectronics.pdf)
2. With **Debug** active, right-click the project and choose **Debug As > STM32 C/C++ Application** to program the board and start the debugger. Double-click the editor margin to set a breakpoint after a device read. Click **Resume** and use **Variables** to inspect the return status and received data.
3. Start with one device. For the IMU, compare the chip ID you read with the datasheet. If the read fails, check power, ground, signal connections and the bus settings. Record the board, the expected value and what you observed. Report the build and the hardware check separately in the PR.

## Review and submit

Check your changes and stage the files you want to submit. This example stages a change to the H533RE test entry point.

```powershell
git status --short --branch
git diff
git add -- avionics/bench-tests/Core/Src/main.c
git diff --staged
```

After reviewing the staged diff, run `git commit -m "Add IMU bench test"` with a message that describes your change.

If you're using a fork, add it once. Replace `YOUR-USERNAME` with your GitHub username. Use `git remote -v` to check the remote names and URLs.

```powershell
git remote add fork https://github.com/YOUR-USERNAME/Project-Neptune.git
git push -u fork HEAD
```

If you have permission to push a branch to the team repo, use `git push -u origin HEAD`. Open a pull request from your branch into the team's `master` and summarize what you changed and checked.
