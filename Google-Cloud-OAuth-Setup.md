### 1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
### 2. Sign in with your Google account
### 3. In the navigation bar, click “Select a project”
<img width="1019" height="133" alt="google_key2" src="https://github.com/user-attachments/assets/b6656691-12bd-4720-8623-2dadbb2a7e76" /> <br>

### 4. Click “New Project”
<img width="789" height="464" alt="google_key3" src="https://github.com/user-attachments/assets/6b961668-cead-4d17-8708-34590e1441a3" /> <br>

### 5. Name your project “Chithara”, then click “Create”
<img width="727" height="478" alt="google_key4" src="https://github.com/user-attachments/assets/58be3978-2334-4843-8bc1-1f9f7d66cab9" /> <br>

### 6. Click the project selector in the navigation bar and make sure your new project is selected

<img width="1000" height="98" alt="google_key4_5" src="https://github.com/user-attachments/assets/5a027c40-75e9-4426-a78b-3d5cbb79314d" /> <br>
<img width="700" height="555" alt="google_key4_6" src="https://github.com/user-attachments/assets/bf958e1b-ea8b-483d-8810-b23f237452ec" /> <br>


### 7. Click the hamburger menu (☰) to open the left sidebar, then go to APIs & Services > OAuth consent screen
<img width="584" height="868" alt="google_key5" src="https://github.com/user-attachments/assets/12aa6ed3-8eee-481f-a3c9-cdca7ffb1c45" /> <br>

### 8. On the Overview page, click “Get Started”
<img width="1000" height="606" alt="google_key6" src="https://github.com/user-attachments/assets/562dd3ed-8753-4687-9de5-21d2a1426303" /> <br>


### 9. Enter your app name to be "Chithara" and user support email, then click “Next”
<img width="841" height="449" alt="google_key7" src="https://github.com/user-attachments/assets/160e58b6-c76a-4d43-a386-a55ce1815050" /> <br>

### 10. Choose “External”, then click “Next”
<img width="768" height="542" alt="google_key8" src="https://github.com/user-attachments/assets/2a3fe80e-604b-4e48-9f6f-061a487ec079" /> <br>

### 11. Enter your contact email, then click “Next”
<img width="708" height="260" alt="google_key9" src="https://github.com/user-attachments/assets/f062209e-6672-452d-b284-0d54140703ff" /> <br>

### 12. Click “Agree”, then “Continue”, and finally “Create”
<img width="758" height="285" alt="google_key10" src="https://github.com/user-attachments/assets/22f8a1bc-2e63-4d30-94e9-b6a818ff708b" /> <br>

### 13. Open the hamburger menu again and go to APIs & Services > Credentials
<img width="580" height="885" alt="google_key11" src="https://github.com/user-attachments/assets/74bc1297-9755-4ee7-b389-f44e17c77c18" /> <br>

### 14. Click “+ Create Credentials”, then select “OAuth client ID”
<img width="802" height="523" alt="google_key12" src="https://github.com/user-attachments/assets/ed7f3a2a-48d4-4263-baa6-d47420a0af4a" /> <br>

### 15. Set the application type to “Web application”, then name it “Chithara”
<img width="722" height="459" alt="google_key13" src="https://github.com/user-attachments/assets/f4e47cb0-b6e0-4529-949b-f7062ae42c7d" /> <br>

### 16. Under Authorized JavaScript origins, click “Add URI” and enter: http://127.0.0.1:8000
<img width="639" height="278" alt="google_key14" src="https://github.com/user-attachments/assets/71ae3f79-b54d-42e3-a58e-6c71fe809ea1" /> <br>

### 17. Under Authorized redirect URIs, click “Add URI” and enter: http://127.0.0.1:8000/accounts/google/login/callback/
<img width="633" height="268" alt="google_key15" src="https://github.com/user-attachments/assets/b3aac2cf-e81b-4025-a7d0-acfd0783ee50" /> <br>

### 18. Click “Create”
<img width="587" height="89" alt="google_key16" src="https://github.com/user-attachments/assets/e55c000d-65fd-4160-8b10-7e5775d2ca20" /> <br>

### 19. On the Credentials page, click your “Chithara” OAuth client
<img width="872" height="489" alt="google_key17" src="https://github.com/user-attachments/assets/4d2e90be-6bbe-4092-80bc-8921b6fb3131" /> <br>

### 20. Under Additional information, copy the Client ID and Client Secret and paste them into your .env file (refer to “Basic setup instructions – Step 4”) 
<img width="893" height="632" alt="google_key18" src="https://github.com/user-attachments/assets/3f4ac2af-73ed-4eb9-b99d-0087c851f819" /> <br>

