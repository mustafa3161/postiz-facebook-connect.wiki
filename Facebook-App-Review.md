pages_manage_metadata

Needed to retrieve Facebook Page information (name, ID, category) so users can select which Pages to connect inside Postiz.

pages_read_engagement

Needed to display basic engagement metrics for scheduled and published posts (likes, comments, shares) inside the dashboard.

pages_manage_posts

Required to publish, schedule, edit, and delete posts on Facebook Pages on behalf of the user through Postiz.

business_management (if used)

Required to allow users to select Pages managed through their Business Manager accounts.

How the App Uses These Permissions

User logs into Postiz.

User connects Facebook.

User selects Pages they manage.

User creates a post and schedules it.

At the scheduled time, Postiz publishes the post via Facebook Graph API.

Tokens are securely stored and encrypted.

User can revoke access anytime.

Data Flow Explanation (for reviewers)

Authentication: Facebook OAuth

Storage: Encrypted access tokens

Usage: API calls only for scheduling and publishing

No data resale

No ads targeting

No message reading

No personal timeline posting (Pages only)