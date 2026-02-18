# Auto Documentation Generator

An AI-powered web application that automatically generates comprehensive project documentation from GitHub repositories.

## Features

- 🔐 **GitHub Authentication** - Sign in with GitHub using Clerk
- 📁 **Repository Access** - Browse and select from your GitHub repositories
- 🤖 **AI-Powered Content** - Uses Google Gemini AI to generate intelligent documentation
- 📄 **12-Section Documentation** - Complete project documentation including:
  - Abstract
  - Table of Contents
  - Introduction
  - Literature Review
  - Problem Definition
  - Proposed System
  - System Architecture
  - Technology Used
  - Implementation
  - Testing
  - Results
  - Conclusion
- 📥 **PDF Export** - Download beautifully formatted PDF documentation
- 🎨 **Modern UI** - Built with Next.js and Tailwind CSS

## Tech Stack

- **Framework**: Next.js 16 with App Router
- **Authentication**: Clerk with GitHub OAuth
- **GitHub API**: Octokit REST API
- **AI**: Google Gemini API
- **PDF Generation**: Puppeteer
- **Styling**: Tailwind CSS 4
- **Language**: TypeScript

## Prerequisites

- Node.js 18+ installed
- GitHub account
- Clerk account (free tier available)
- Google Gemini API key (free tier available)

## Setup Instructions

### 1. Clone the Repository

```bash
cd c:\implementation\doc-generator
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Clerk Authentication

1. Go to [clerk.com](https://clerk.com) and create a free account
2. Create a new application
3. Enable GitHub OAuth provider in the Clerk dashboard:
   - Go to "Configure" → "SSO Connections" → "OAuth"
   - Enable GitHub
   - Follow the instructions to set up GitHub OAuth
4. Copy your Clerk API keys

### 4. Get Google Gemini API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key (free tier available)
3. Copy the API key

### 5. Configure Environment Variables

Create a `.env.local` file in the project root and add:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

# Clerk URLs
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard

# Google Gemini API
GEMINI_API_KEY=your_gemini_api_key
```

### 6. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Usage

1. **Sign In**: Click "Sign in with GitHub" on the landing page
2. **Authorize**: Grant access to your GitHub repositories
3. **Select Repository**: Choose a repository from your dashboard
4. **Generate Documentation**: Click "Generate Documentation" button
5. **Download PDF**: Once generated, click "Download PDF" to get your documentation

## Project Structure

```
doc-generator/
├── app/                          # Next.js app directory
│   ├── api/                      # API routes
│   │   └── generate/
│   │       ├── documentation/    # Documentation generation endpoint
│   │       └── pdf/              # PDF generation endpoint
│   ├── dashboard/                # Dashboard pages
│   │   ├── page.tsx              # Repository listing
│   │   └── [...repo]/            # Repository detail page
│   ├── sign-in/                  # Authentication pages
│   ├── layout.tsx                # Root layout with Clerk
│   └── page.tsx                  # Landing page
├── lib/                          # Core libraries
│   ├── github/
│   │   ├── client.ts             # GitHub API client
│   │   └── analyzer.ts           # Code analysis engine
│   ├── documentation/
│   │   └── generator.ts          # AI documentation generator
│   └── pdf/
│       └── generator.ts          # PDF export functionality
├── types/                        # TypeScript type definitions
│   ├── github.ts
│   └── documentation.ts
└── middleware.ts                 # Clerk authentication middleware
```

## How It Works

1. **Authentication**: Users sign in with GitHub via Clerk, which provides a GitHub access token
2. **Repository Selection**: The app fetches user repositories using the GitHub API
3. **Code Analysis**: When a repository is selected, the analyzer:
   - Fetches all files from the repository
   - Extracts dependencies from package.json, requirements.txt, etc.
   - Detects programming languages and test frameworks
   - Analyzes code structure and statistics
4. **Documentation Generation**: Google Gemini AI generates:
   - Abstract and introduction based on README
   - Literature review of technologies used
   - Problem definition and proposed system
   - Architecture diagrams using Mermaid
   - Implementation details with code snippets
   - Testing strategies and results
   - Conclusion with insights
5. **PDF Export**: Puppeteer converts the markdown documentation to a professionally formatted PDF

## Limitations

- Repository file limit: 100 files (for performance)
- File size limit: 500KB per file
- GitHub API rate limit: 5,000 requests/hour (authenticated)
- Gemini API free tier limits apply

## Future Enhancements

- Support for private repositories
- Custom documentation templates
- Multiple export formats (Markdown, HTML, DOCX)
- Batch documentation generation
- Documentation versioning
- Custom AI prompts

## Troubleshooting

### "GitHub token not found"
- Make sure you've enabled GitHub OAuth in your Clerk dashboard
- Try signing out and signing in again

### "Failed to generate documentation"
- Check that your Gemini API key is valid
- Ensure the repository is accessible
- Check the browser console for detailed error messages

### PDF generation fails
- Puppeteer requires additional dependencies on some systems
- On Windows, it should work out of the box
- On Linux, you may need to install chromium dependencies

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
