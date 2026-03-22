# AI Legislative Analyzer

A production-ready web application that simplifies Indian legal and parliamentary documents into easy-to-understand summaries using AI-powered analysis.

## Features

### Core Functionality
- **Document Processing**: Upload legal documents (TXT, PDF) up to 100k+ tokens
- **Intelligent Chunking**: Automatic document chunking with map-reduce summarization
- **Multilingual Support**: Generate analyses in English, Hindi (हिंदी), and Telugu (తెలుగు)
- **Comprehensive Analysis**:
  - Simple summary in common language
  - Key points in bullet format
  - Impact on citizens
  - Pros and Cons analysis
  - Information Density Score

### User Interface
- Clean, modern dashboard with responsive design
- Real-time upload and processing status
- Grid and Timeline view modes
- Search and filter functionality
- Detailed analysis modal with full breakdown
- Statistics dashboard showing:
  - Total analyses
  - Average density score
  - Total tokens used

### Technical Features
- Optimized token usage with chunking strategy
- Async processing for large documents
- Database persistence (Supabase)
- Edge functions for serverless processing
- Error handling and rate limit management

## Tech Stack

- **Frontend**: React 18 + TypeScript + Tailwind CSS
- **Backend**: Supabase Edge Functions (Deno)
- **AI**: OpenAI API (GPT-4o, GPT-4o-mini)
- **Database**: Supabase (PostgreSQL)
- **Build Tool**: Vite
- **Icons**: Lucide React

## Project Structure

```
.
├── src/
│   ├── components/
│   │   ├── DocumentUpload.tsx      # Document upload with language selection
│   │   ├── AnalysisCard.tsx        # Card view for analyses
│   │   ├── AnalysisDetail.tsx      # Full analysis modal
│   │   ├── SearchFilter.tsx        # Search and filter controls
│   │   └── AnalysisTimeline.tsx    # Timeline view of analyses
│   ├── hooks/
│   │   └── useAnalyses.ts          # Custom hook for fetching analyses
│   ├── lib/
│   │   └── supabase.ts             # Supabase client configuration
│   ├── types/
│   │   └── database.ts             # TypeScript types
│   ├── App.tsx                     # Main application component
│   ├── main.tsx                    # Application entry point
│   └── index.css                   # Global styles
├── supabase/
│   └── functions/
│       ├── analyze-document/       # AI analysis edge function
│       │   └── index.ts
│       └── get-analyses/           # Fetch analyses edge function
│           └── index.ts
├── sample-documents/
│   └── sample-bill.txt             # Sample legal document for testing
└── package.json
```

## Setup Instructions

### Prerequisites
- Node.js 18+ and npm
- OpenAI API key

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
The `.env` file already contains Supabase credentials. You need to add your OpenAI API key to the Supabase Edge Function secrets.

### 3. Add OpenAI API Key
You need to configure the OpenAI API key as a secret for the Edge Functions. The system will guide you through this when you first try to analyze a document.

### 4. Start Development Server
```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### 5. Build for Production
```bash
npm run build
```

## Database Schema

### Tables

#### `documents`
Stores metadata about uploaded legal documents:
- `id` (uuid) - Primary key
- `title` (text) - Document name
- `file_url` (text) - Storage URL
- `file_type` (text) - File type
- `file_size` (bigint) - Size in bytes
- `token_count` (integer) - Estimated tokens
- `upload_date` (timestamptz) - Upload timestamp
- `created_at` (timestamptz) - Creation timestamp

#### `analyses`
Stores AI-generated analysis results:
- `id` (uuid) - Primary key
- `document_id` (uuid) - Foreign key to documents
- `language` (text) - Output language
- `simple_summary` (text) - Easy summary
- `key_points` (jsonb) - Array of key points
- `citizen_impact` (text) - Impact description
- `pros_cons` (jsonb) - Pros and cons object
- `density_score` (numeric) - Info density (0-100)
- `processing_time` (integer) - Processing duration
- `tokens_used` (integer) - Tokens consumed
- `created_at` (timestamptz) - Creation timestamp

## Edge Functions

### analyze-document
Processes legal documents using AI:
- Chunks large documents (12k tokens per chunk with overlap)
- Map-reduce summarization pipeline
- Generates comprehensive analysis
- Saves to database
- Returns analysis ID

**Endpoint**: `POST /functions/v1/analyze-document`

**Request Body**:
```json
{
  "documentId": "uuid",
  "documentText": "string",
  "title": "string",
  "language": "english" | "hindi" | "telugu"
}
```

### get-analyses
Retrieves analyses with search and filter:
- Search by summary/impact text
- Filter by language
- Pagination support
- Joins with document metadata

**Endpoint**: `GET /functions/v1/get-analyses`

**Query Parameters**:
- `search` - Search term
- `language` - Language filter
- `limit` - Results limit
- `id` - Get specific analysis

## How to Use

### 1. Upload a Document
- Click on the upload section
- Select your preferred output language (English/Hindi/Telugu)
- Choose a TXT or PDF file containing a legal document
- Wait for processing (typically 1-3 minutes for large documents)

### 2. View Analyses
- Browse analyses in grid or timeline view
- Use search to find specific content
- Filter by language
- Click on any card to view full details

### 3. Explore Analysis Details
- View comprehensive summary
- Read key points
- Understand citizen impact
- Compare pros and cons
- Check density score and token usage

## Sample Document

A sample legal document is provided in `sample-documents/sample-bill.txt` for testing. This is a mock Digital India Data Protection Bill demonstrating the types of documents the system can analyze.

## Architecture

### Document Processing Pipeline

1. **Upload**: User uploads document and selects language
2. **Metadata Storage**: Document metadata saved to database
3. **Chunking**: Document split into manageable chunks (max 12k tokens)
4. **Map Phase**: Each chunk summarized independently
5. **Reduce Phase**: Chunk summaries combined into final analysis
6. **Analysis Generation**: AI generates:
   - Simple summary
   - Key points
   - Citizen impact
   - Pros and cons
7. **Storage**: Complete analysis saved to database
8. **Display**: Results shown to user

### Token Optimization

- Uses GPT-4o-mini for chunk summarization (cost-effective)
- Uses GPT-4o for final comprehensive analysis (higher quality)
- Implements overlap between chunks to maintain context
- Calculates information density score as value metric

## API Integration

The application uses:
- **OpenAI GPT-4o**: Final comprehensive analysis
- **OpenAI GPT-4o-mini**: Efficient chunk summarization
- **Supabase**: Database and edge functions
- **Supabase Storage**: (Optional) For PDF file storage

## Error Handling

- File validation (type, size, content)
- API rate limit handling
- Network error recovery
- User-friendly error messages
- Processing status indicators

## Future Enhancements

Potential features for expansion:
- Real-time government policy API integration
- PDF parsing for better extraction
- More Indian languages (Tamil, Bengali, etc.)
- Comparison between multiple bills
- Export analysis as PDF/Word
- User authentication for personal history
- Email notifications when analysis completes
- Batch processing for multiple documents

## Performance Considerations

- Chunks processed sequentially to avoid rate limits
- Estimated processing time: 1-3 minutes for 50k+ token documents
- Average token usage: 15k-30k tokens per document analysis
- Database queries optimized with indexes
- Responsive UI with loading states

## Security

- Row Level Security (RLS) enabled on all tables
- Public read access for analyses (citizen-facing)
- API keys stored as environment variables
- No sensitive data logged
- CORS properly configured

## License

This project is created for educational and civic purposes.

## Support

For issues or questions about the application, please refer to the codebase or contact the development team.
