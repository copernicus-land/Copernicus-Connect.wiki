The Settings menu gives access to following settings:

- [User](#user)
- [Terms and Condition](#Terms-and-Condition)
- [Paths](#Paths)
- [Set Limit in Search](#Set-Limit-in-Search)

<img width="219" height="169" alt="image" src="https://github.com/user-attachments/assets/d2ccb60d-457a-417b-a98c-581d055a89ff" />

## User

**🔑 WEkEO Login**

To use the plugin, a **valid WEkEO account** is required.  
Enter your username and password in the login window and click **Save**.  
You can create a free account via the [registration page](https://www.wekeo.eu/).

⚠️ Note: Username and password are stored in plain text in your user profile.

---

**🖼 Example Login Window**

<img width="522" height="292" alt="image" src="https://github.com/user-attachments/assets/925b21cd-e87d-4e4e-8660-c1d4aed45e3f" />

---

**🛠 Troubleshooting Login Issues**

If you experience login problems, you can manually check and update the stored credentials in the hidden **`.hdarc`** file:

- **Windows**  
  `C:\Users\[your username]\.hdarc`  
  *(Enable “Show hidden files” in Windows Explorer)*

- **Linux / macOS**  
  `~/.hdarc`

Open the `.hdarc` file with a text editor (e.g., Notepad on Windows, nano/vi on Linux, or TextEdit on macOS) and update the `username` and `password` values so they match your WEkEO account.  
Save the file and try logging in again.

## Terms and Condition

<img width="791" height="638" alt="image" src="https://github.com/user-attachments/assets/86386323-d941-482b-b18d-60f6a998d391" />

The plugin provides a **Terms and Conditions** form where you can review and accept the licenses for different Copernicus data services (e.g., ECMWF, Land Monitoring, Sentinel, Marine Service, etc.).  

- You have the option to **accept licenses upfront** before downloading any data.  
- If you have not accepted the required license in advance, the plugin will prompt you to review and accept it **at the moment you request data**.  
- You can click **Terms and conditions** next to each item to read the full license text before accepting.  
- Once accepted, your choice is saved and you will not be prompted again for the same service.  

⚠️ Note: Accepting the applicable license terms is mandatory in order to access and download Copernicus datasets through the plugin.

## Paths

<img width="357" height="128" alt="image" src="https://github.com/user-attachments/assets/1405c21d-b416-4afc-9c20-5faf080b787d" />

In this dialog you can set the **default download folder** for Copernicus data.  

- Enter the desired folder path manually, or click **Browse…** to select it.  
- Click **Save** to confirm your choice.  
- The selected folder will be used as the default location for all future downloads.

## Set Limit in Search

<img width="357" height="126" alt="image" src="https://github.com/user-attachments/assets/2611ef9a-a017-443b-8e62-a5a0ed60f084" />

Here you can set the default maximum number of results to return when downloading. Set to 0 to return all results.


