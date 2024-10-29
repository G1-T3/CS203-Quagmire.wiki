# Retrieving Private Token
1. Navigate to [Firebase Console](https://console.firebase.google.com/u/6/project/quagmire-smu/overview?pli=1)

2. Click on the settings icon

    ![image](https://github.com/user-attachments/assets/22c4f9db-5d64-4b29-9ead-a48f80cdc325)

3. Select "Project Settings"

    ![image](https://github.com/user-attachments/assets/a43d9839-b428-433e-b66e-5a9c7f363276)

4. Go to the "Service accounts" tab.

    ![image](https://github.com/user-attachments/assets/8f28c4cd-e2d7-4458-9b79-b8953900cce4)

5. Click on the "Java" field.

    ![image](https://github.com/user-attachments/assets/599f510f-83c2-494c-8a7e-b0689ab37c06)

6. Click "Generate new private key" to download the JSON file containing your private key.

    ![image](https://github.com/user-attachments/assets/d453a3ee-d7a9-4595-9873-cba26971504e)
    ![image](https://github.com/user-attachments/assets/7c9ea4ef-434f-43af-80fa-de0f41a12997)

# Spring Boot Backend Setup

> [!IMPORTANT]  
> DO NOT push your private key onto git!

1. Create a folder called `.firebase` in `backend`

2. Place the JSON file into `backend\.firebase`

3. Navigate to `backend\src\main\resources\application.yml` and update `firebase.credentials.path` with your file name

    ```yaml
    firebase:
        credentials:
            path: '.firebase\quagmire-smu-firebase-adminsdk-7qc2z-<private-key>.json'  # Insert path to private key here
        storage:
            url: 'https://firebasestorage.googleapis.com/v0/b'
            bucket: 'quagmire-smu.appspot.com'
    ```
4. Ensure that you are able to build and run the backend.

## Using `FileStorageService.java` for file uploads

- Autowire `FileStorageService` in your class
    ```java
    @Autowired
    private FileStorageService fileStorageService;
    ```

- [FILE ONLY] Upload
    ```java
    @PostMapping()
    public ResponseEntity<String> uploadFile(@RequestBody MultipartFile file) {
        try {
            String fileUrl = fileStorageService.uploadFile("profile-picture", file.getOriginalFilename(), file);
            return ResponseEntity.ok(fileUrl);
        } catch (IOException e) {
            return ResponseEntity.status(500).body("File upload failed: " + e.getMessage());
        }
    }
    ```

- [FILE and JSON] Upload
    ```java
    @PutMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<PlayerProfile> updateProfile(
            @RequestPart("id") String id,
            @RequestPart("profileUpdates") PlayerProfileDTO profileUpdates,
            @RequestPart(value = "profileImage", required = false) MultipartFile profileImage) throws IOException {

        PlayerProfile updatedProfile = playerProfileService.updateProfile(UUID.fromString(id), profileUpdates, profileImage);
        return ResponseEntity.ok(updatedProfile);
    }
    ```

# Frontend consumption of API
```typescript
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();

    // Create FormData object
    const formData = new FormData();

    // Add the id
    formData.append("id", playerProfileRequest.id);

    // Add the profile updates as a JSON string
    formData.append(
      "profileUpdates",
      new Blob([JSON.stringify(playerProfileRequest.profileUpdates)], {
        type: "application/json",
      })
    );

    // Add the profile image if it exists and is not empty
    if (playerProfileRequest.profileImage.size > 0) {
      formData.append("profileImage", playerProfileRequest.profileImage);
    }

    axiosInstance
      .put(new URL(`/profile`, API_URL).toString(), formData, {
        headers: {
          "Content-Type": "multipart/form-data",
        },
      })
```
> Not sure about alternatives without using Blob do suggest and update accordingly