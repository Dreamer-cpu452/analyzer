# Setup Guide - AI Legislative Analyzer

## Quick Start

### Step 1: Install Dependencies
```bash
npm install
```

### Step 2: Configure OpenAI API Key

The application requires an OpenAI API key to function. Here's how to set it up:

#### Option A: Get an OpenAI API Key
1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Sign up or log in
3. Navigate to [API Keys](https://platform.openai.com/api-keys)
4. Click "Create new secret key"
5. Copy the key (it starts with `sk-`)

#### Option B: Add the Key to Supabase
The OpenAI API key needs to be added as a secret to your Supabase Edge Functions:

**Important**: The application will show you a clear error message when you try to analyze a document without the API key configured. The error will guide you to add the key.

When you see the error, you'll know that you need to configure `OPENAI_API_KEY` in your Supabase Edge Function secrets.

### Step 3: Start Development Server
```bash
npm run dev
```

Visit `http://localhost:5173` to see the application.

### Step 4: Test with Sample Document
1. Open the application in your browser
2. Select a language (English, Hindi, or Telugu)
3. Upload the sample document from `sample-documents/sample-bill.txt`
4. Wait for the AI analysis to complete (1-3 minutes)
5. View the comprehensive analysis

## What Gets Analyzed?

The AI analyzes legal documents and provides:

1. **Simple Summary**: Easy-to-understand explanation in common language
2. **Key Points**: 5-7 bullet points highlighting the most important aspects
3. **Citizen Impact**: How this law/bill affects everyday citizens
4. **Pros & Cons**: Balanced view of positive and negative aspects
5. **Density Score**: Information value metric (0-100)

## Expected Token Usage

For reference, analyzing a typical legal document:
- **Small document** (5k tokens): ~8k-12k tokens used
- **Medium document** (20k tokens): ~15k-25k tokens used
- **Large document** (50k+ tokens): ~25k-40k tokens used

The system uses a combination of GPT-4o-mini (for chunking) and GPT-4o (for final analysis) to optimize cost and quality.

## Supported Languages

Output can be generated in:
- **English**: Standard analysis
- **Hindi (हिंदी)**: Full analysis in Hindi
- **Telugu (తెలుగు)**: Full analysis in Telugu

## Supported Document Formats

Currently supported:
- **.txt files**: Plain text legal documents
- **.pdf files**: PDF documents (text content will be extracted)

## Processing Time

Processing time depends on document size:
- Small documents (<10k tokens): 30-60 seconds
- Medium documents (10k-30k tokens): 1-2 minutes
- Large documents (30k-100k tokens): 2-4 minutes

The system shows real-time progress during processing.

## Database

All analyses are automatically saved to the Supabase database and can be:
- Searched by content
- Filtered by language
- Viewed in grid or timeline format
- Accessed anytime from the dashboard

## Troubleshooting

### "OpenAI API key not configured" Error
- You need to add your OpenAI API key to Supabase Edge Function secrets
- The application will show you this error the first time you try to analyze a document
- Follow the instructions in the error message

### Document Upload Fails
- Ensure the file is in TXT or PDF format
- Check that the file contains substantial text (more than 100 characters)
- Verify your internet connection

### Analysis Takes Too Long
- Large documents (50k+ tokens) can take 2-4 minutes
- This is normal due to chunking and comprehensive analysis
- The system will show progress indicators

### Search Not Finding Results
- Try broader search terms
- Check that you haven't applied conflicting filters
- Ensure analyses exist in the database

## Architecture Overview

```
User Upload
    ↓
Document Metadata Saved
    ↓
Text Extraction
    ↓
Document Chunking (12k tokens/chunk)
    ↓
Parallel Chunk Summarization (GPT-4o-mini)
    ↓
Combine Summaries
    ↓
Final Comprehensive Analysis (GPT-4o)
    ↓
Save to Database
    ↓
Display to User
```

## API Costs (Approximate)

Based on OpenAI pricing:
- Small document: $0.02 - $0.05
- Medium document: $0.05 - $0.15
- Large document: $0.15 - $0.40

Costs vary based on document complexity and chosen language.

## Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type checking
npm run typecheck

# Linting
npm run lint
```

## Project Files

Key files you might want to customize:

- `src/App.tsx` - Main application component
- `src/components/DocumentUpload.tsx` - Upload interface
- `supabase/functions/analyze-document/index.ts` - AI analysis logic
- `tailwind.config.js` - Styling configuration

## Next Steps

After setup:
1. Upload sample document to test the system
2. Try different languages
3. Explore the search and filter features
4. View analyses in both grid and timeline modes
5. Click on analyses to see full details

## Getting Help

If you encounter issues:
1. Check this setup guide
2. Review the main README.md
3. Check browser console for errors
4. Verify all environment variables are set
5. Ensure OpenAI API key is valid and has credits

## Production Deployment

For production deployment:
1. Build the application: `npm run build`
2. Deploy the `dist` folder to your hosting service
3. Ensure Supabase Edge Functions are deployed
4. Configure production environment variables
5. Test with sample documents before going live
