2026-12-14

# Check Apple notarization access before building WhisperASR

The v0.17.0 release stopped after signing because Apple rejected the configured Keychain credentials. By then the release script had replaced the previous ZIP with an unstapled submission archive.

The script now checks access before compiling. It can use a team API key from local configuration or an explicitly selected Keychain profile. The private key stays outside the repository. Running `bash Scripts/release.sh --check` verifies access without uploading a build.

The submission archive and final ZIP are built in a temporary directory. The previous ZIP stays in place until Apple accepts the submission, the stapled ticket and signature validate, Gatekeeper accepts the app, and the archive passes its integrity check.

Apple accepted the authentication check. Nine isolated release tests covered both authentication paths, missing configuration, rejected submissions, verification failures, and successful packaging.
