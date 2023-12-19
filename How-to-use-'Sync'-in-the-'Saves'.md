## Summary

You could use Git remote address to sync your 'Saves'.

Just fill in the 'Saves' with your repository URL and click 'Sync'.

<img width="673" alt="image" src="https://github.com/talesofai/comfyui-browser/assets/828837/db30bf33-0cfd-4fc6-8dce-cdc48a78629c">


## If I don't config SSH private key on the machine, for example, my ComfyUI is running on the cloud

#### 1. Open [GitHub - Developer Settings](https://github.com/settings/tokens?type=beta) to generate a new token

  - You could select only the repository you want to sync to grant permission
<img width="508" alt="image" src="https://github.com/talesofai/comfyui-browser/assets/828837/39308665-40b1-4af6-990b-318f4ce02055">

  - Remember to grant content read and write permission
<img width="789" alt="image" src="https://github.com/talesofai/comfyui-browser/assets/828837/414ddb83-d8ea-445f-b478-ca8605f6129c">

#### 2. Get your sync URL

  - The format is `https://oauth2:{your_token}@github.com/{username}/{repository}.git`

  - Example:
`https://oauth2:github_pat_11AaphAWRmukVI_LcV77OB2C5VGW12biv@github.com/tzwm/comfyui-workflows.git`

#### 3. Fill in this URL into the 'Saves'

  - Save this URL and click Sync
<img width="671" alt="image" src="https://github.com/talesofai/comfyui-browser/assets/828837/a1873d2b-3d92-42fa-8b42-7858a8c21e48">
