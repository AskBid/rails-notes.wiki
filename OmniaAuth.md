[google-oauth2](https://medium.com/@jenn.leigh.hansen/google-oauth2-for-rails-ba1bcfd1b863)

- go to [Google Dev Console](https://console.developers.google.com/cloud-resource-manager).
- Create Project.
- Go to API and Services
- Go to Auth Consent Screen
- Next you will find yourself on the Credentials page. 
- `+ Create Credentials`
- Create OAuth client ID
- Add an Authorized Redirect URI of `http://localhost:3000/auth/google_oauth2/callback`. Then click “Create”. add other URIs once your app is in production.
- Click on the OAuth 2.0 Client IDs Name created to look at Client ID and Secret
- 
