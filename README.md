# Phuket Seagrass Monitoring

A web app I co-developed with a teammate to support seagrass monitoring in Phuket, Thailand. It is designed to let members of the public submit photos that researchers can use to track seagrass health over time.

[Open the live demo](https://sgm-seagrass.vercel.app/app/)

## Explore the demo

- The onboarding screens explain how public photo submissions support seagrass monitoring.
- The app opens in Thai and offers an English language option.
- You can view the onboarding without an account. Sign-in is required to continue to the submission workflow.

## My Contribution

I worked with my teammate across data collection, model troubleshooting, and web development.

- Collected seagrass data for training the image analysis model.
- Supported the [backend photo analysis workflow](#backend-architecture) by investigating and helping resolve issues with the model used to analyze survey photos. The workflow runs through a Python worker on GitHub Actions and stores analysis results in Supabase.
- Co-developed the web application for the seagrass monitoring project.

## Backend Architecture

1. Volunteers upload survey photos from the mobile app or web capture interface. Supabase Storage holds the photos, and PostgreSQL stores observation records and analysis results.
2. A Python worker running on GitHub Actions checks for new photos, analyzes them, and saves its results back to Supabase.
3. Administrators review pending observations in the admin panel and approve them for publication.
4. The public web dashboard displays only published observations.

```mermaid
flowchart LR
    Capture["Mobile app / web capture"] -->|Upload photos| DB[("Supabase Storage + PostgreSQL")]
    Worker["Python worker on GitHub Actions"] -->|Check for new photos| DB
    DB -->|Provide photos for analysis| Worker
    Worker -->|Save analysis results| DB
    DB -->|Provide pending observations| Admin["Admin panel"]
    Admin -->|Approve and publish| DB
    DB -->|Published observations only| Dashboard["Public web dashboard"]
```
