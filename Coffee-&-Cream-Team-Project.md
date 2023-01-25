# I-CUBE-LRWAN 2.1.0
First, we have tried the [I-CUBE-LRWAN version 2.1.0 software expansion package](https://www.st.com/en/embedded-software/i-cube-lrwan.html). We loaded the Ping Pong example project for the Nucleo L152RE board. STM32CubeIDE has built and flashed the project successfully, but it did not work out of the box.

It seems the shield does not work with the newer versions of the I-CUBE-LRWAN (>1.2.2) and the only available one is 2.1.0.

# Older versions of I-CUBE-LRWAN
We have found the older versions of the I-CUBE-LRWAN software extension on [STM's Japanese website](https://www.stmcu.jp/design/sw_dev/firmware/54690/). It does require an account to download (which even then does not work ~90% of the time) and the website is in Japanese only, so the 1.1.0 version of I-CUBE-LRWAN has been committed to the repository. For other versions please contact @piotrs112.

# Patching the I-CUBE-LRWAN
[The official shield repo](https://github.com/USIWP1Module/USI_I-NUCLEO-LRWAN1) instructs to patch the I-CUBE-LRWAN with some code changes, mainly in the driver to properly change the antenna read/write modes. The uploaded I-CUBE-LRWAN v1.1.0 has already been patched with these changes. For the unpatched version of the software extension please revert the patch commit.

# Testing the patched I-CUBE-LRWAN
We've opened the software extension in STM32CubeIDE and imported the projects. The IDE tried to import the projects and convert/substructure them to a newer format (we were mainly interested in the Ping Pong example), but after the process we're left with a warning mark on the project for the STM32L152RE dev board and SX1217 LoRa module combo. The process informed about a log file with warnings, but there isn't one in the project folder. This problem has not been resolved and the patched library has not been tested, since there's no build target option for this project.

![image](https://user-images.githubusercontent.com/37670054/199594219-7a9025bc-5c44-47f5-9aa1-36b05b7ab2c4.png)


# Patching the newest version of I-CUBE-LRWAN
Instead, we have tried to patch the I-CUBE-LRWAN v2.1.0, since we had success with at least flashing it. After patching the build did not succeed and the IDE complained about not having the `RADIO_ANT2_SWITCH_PIN` constant declared.