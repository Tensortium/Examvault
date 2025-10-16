# ExamVault Portal Design Document

## Overview

ExamVault is a comprehensive AI-powered examination paper portal designed for MIT Vishwaprayag University. The system provides a centralized platform for students to access past examination papers with intelligent search capabilities, while offering faculty and administrators powerful tools for paper management and analytics.

The architecture follows a modern microservices approach with a React-based frontend, Supabase backend-as-a-service, and dedicated AI processing services. The system emphasizes security, scalability, and user experience while providing advanced AI-driven features for enhanced learning outcomes.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application<br/>Next.js/React]
        MOBILE[Mobile App<br/>Future Phase]
    end
    
    subgraph "API Gateway & Auth"
        GATEWAY[API Gateway<br/>Supabase Edge Functions]
        SSO[University SSO<br/>SAML/OAuth]
    end
    
    subgraph "Core Services"
        API[Core API<br/>Supabase]
        DB[(PostgreSQL<br/>Database)]
        STORAGE[File Storage<br/>Supabase Storage]
    end
    
    subgraph "AI Services"
        AI_API[AI Service<br/>FastAPI/Python]
        ML_MODELS[ML Models<br/>Topic Analysis, QA Generation]
        VECTOR_DB[(Vector Database<br/>Embeddings)]
    end
    
    subgraph "External Integrations"
        SHAREPOINT[SharePoint API]
        GDRIVE[Google Drive API]
        CALENDAR[Academic Calendar API]
    end
    
    subgraph "Background Services"
        INGESTION[Paper Ingestion Service]
        SCHEDULER[Task Scheduler]
        MONITOR[System Monitoring]
    end
    
    WEB --> GATEWAY
    GATEWAY --> SSO
    GATEWAY --> API
    API --> DB
    API --> STORAGE
    API --> AI_API
    AI_API --> ML_MODELS
    AI_API --> VECTOR_DB
    INGESTION --> SHAREPOINT
    INGESTION --> GDRIVE
    INGESTION --> CALENDAR
    SCHEDULER --> INGESTION
    MONITOR --> API
    MONITOR --> AI_API
```

### Technology Stack

**Frontend:**
- Next.js 14 with React 18
- TypeScript for type safety
- Tailwind CSS for styling
- React Query for state management
- PDF.js for document viewing

**Backend:**
- Supabase (PostgreSQL, Auth, Storage, Edge Functions)
- Row Level Security (RLS) for data protection
- Real-time subscriptions for live updates

**AI Services:**
- FastAPI with Python 3.11
- Transformers library for NLP models
- Sentence Transformers for embeddings
- PostgreSQL with pgvector for vector storage
- Docker containerization

**Infrastructure:**
- Vercel for frontend deployment
- Supabase Cloud for backend services
- Docker containers for AI services
- CDN for static asset delivery

## Components and Interfaces

### Frontend Components

#### Authentication Module
```typescript
interface AuthService {
  login(): Promise<AuthResult>
  logout(): Promise<void>
  getCurrentUser(): Promise<User | null>
  refreshToken(): Promise<string>
}

interface User {
  id: string
  email: string
  name: string
  role: UserRole
  department: string
  studentId?: string
  employeeId?: string
}

enum UserRole {
  STUDENT = 'student',
  FACULTY = 'faculty',
  COE = 'coe',
  PROGRAM_HEAD = 'program_head',
  ADMIN = 'admin'
}
```

#### Search and Filter Module
```typescript
interface SearchService {
  searchPapers(query: SearchQuery): Promise<SearchResult>
  getFilters(): Promise<FilterOptions>
  semanticSearch(concept: string): Promise<SearchResult>
}

interface SearchQuery {
  keyword?: string
  courseCode?: string
  courseName?: string
  year?: number
  semester?: string
  department?: string
  topics?: string[]
  semantic?: boolean
}

interface SearchResult {
  papers: ExamPaper[]
  totalCount: number
  facets: SearchFacets
  suggestions: string[]
}
```

#### Paper Management Module
```typescript
interface PaperService {
  getPaper(id: string): Promise<ExamPaper>
  downloadPaper(id: string): Promise<Blob>
  getTopicAnalysis(courseCode: string): Promise<TopicAnalysis>
  generateMockPaper(config: MockPaperConfig): Promise<MockPaper>
}

interface ExamPaper {
  id: string
  title: string
  courseCode: string
  courseName: string
  year: number
  semester: string
  department: string
  fileUrl: string
  metadata: PaperMetadata
  topics: Topic[]
  qualityScore: number
  createdAt: Date
  updatedAt: Date
}
```

### Backend API Interfaces

#### Core API Endpoints
```typescript
// Authentication
POST /auth/login
POST /auth/logout
GET /auth/user

// Papers
GET /api/papers
GET /api/papers/:id
POST /api/papers/search
GET /api/papers/:id/download
GET /api/papers/topics/:courseCode

// Admin
POST /api/admin/courses
PUT /api/admin/courses/:id
DELETE /api/admin/courses/:id
GET /api/admin/analytics
POST /api/admin/bulk-upload

// AI Features
POST /api/ai/analyze-topics
POST /api/ai/generate-mock
POST /api/ai/semantic-search
```

#### Database Schema
```sql
-- Users table (managed by Supabase Auth)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  role user_role NOT NULL,
  department TEXT,
  student_id TEXT,
  employee_id TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Courses table
CREATE TABLE courses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  department TEXT NOT NULL,
  credits INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Papers table
CREATE TABLE papers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  course_id UUID REFERENCES courses(id),
  year INTEGER NOT NULL,
  semester TEXT NOT NULL,
  file_path TEXT NOT NULL,
  file_size BIGINT,
  metadata JSONB,
  quality_score DECIMAL(3,2),
  status paper_status DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Topics table
CREATE TABLE topics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  paper_id UUID REFERENCES papers(id),
  name TEXT NOT NULL,
  frequency INTEGER DEFAULT 1,
  importance_score DECIMAL(3,2),
  embedding VECTOR(384)
);
```

### AI Service Architecture

#### Topic Analysis Service
```python
class TopicAnalyzer:
    def __init__(self):
        self.nlp_model = load_model("sentence-transformers/all-MiniLM-L6-v2")
        self.topic_model = BERTopic()
    
    async def analyze_paper(self, paper_content: str) -> List[Topic]:
        # Extract topics using NLP
        topics = self.topic_model.fit_transform([paper_content])
        return self.format_topics(topics)
    
    async def get_course_topics(self, course_code: str) -> TopicAnalysis:
        # Aggregate topics across all papers for a course
        papers = await self.get_course_papers(course_code)
        return self.aggregate_topics(papers)
```

#### Mock Paper Generator
```python
class MockPaperGenerator:
    def __init__(self):
        self.question_generator = QuestionGenerator()
        self.difficulty_classifier = DifficultyClassifier()
    
    async def generate_mock_paper(self, config: MockPaperConfig) -> MockPaper:
        # Generate questions based on historical patterns
        questions = await self.generate_questions(config)
        return MockPaper(questions=questions, config=config)
```

## Data Models

### Core Entities

#### ExamPaper Model
```typescript
interface ExamPaper {
  id: string
  title: string
  courseCode: string
  courseName: string
  year: number
  semester: 'Spring' | 'Fall' | 'Summer'
  department: string
  fileUrl: string
  fileSize: number
  metadata: {
    questionCount: number
    duration: number
    maxMarks: number
    paperType: 'Regular' | 'Supplementary' | 'Improvement'
    language: string
    extractedText?: string
  }
  topics: Topic[]
  qualityScore: number
  status: 'pending' | 'approved' | 'rejected'
  uploadedBy: string
  createdAt: Date
  updatedAt: Date
}
```

#### Topic Model
```typescript
interface Topic {
  id: string
  name: string
  frequency: number
  importanceScore: number
  relatedQuestions: string[]
  embedding: number[]
}

interface TopicAnalysis {
  courseCode: string
  totalPapers: number
  topics: Topic[]
  trendingTopics: Topic[]
  difficultyDistribution: {
    easy: number
    medium: number
    hard: number
  }
}
```

#### User Activity Model
```typescript
interface UserActivity {
  id: string
  userId: string
  action: 'view' | 'download' | 'search' | 'mock_test'
  resourceId: string
  metadata: Record<string, any>
  timestamp: Date
}
```

## Error Handling

### Error Classification
```typescript
enum ErrorType {
  AUTHENTICATION_ERROR = 'auth_error',
  AUTHORIZATION_ERROR = 'authz_error',
  VALIDATION_ERROR = 'validation_error',
  NOT_FOUND_ERROR = 'not_found_error',
  RATE_LIMIT_ERROR = 'rate_limit_error',
  EXTERNAL_SERVICE_ERROR = 'external_service_error',
  AI_SERVICE_ERROR = 'ai_service_error',
  SYSTEM_ERROR = 'system_error'
}

interface ApiError {
  type: ErrorType
  message: string
  code: string
  details?: Record<string, any>
  timestamp: Date
}
```

### Error Handling Strategy
- **Client-side**: Global error boundary with user-friendly messages
- **API Level**: Structured error responses with appropriate HTTP status codes
- **AI Services**: Graceful degradation when AI features are unavailable
- **External APIs**: Retry logic with exponential backoff
- **Database**: Transaction rollback and connection pooling

### Monitoring and Alerting
- Real-time error tracking with Sentry
- Performance monitoring with custom metrics
- Health checks for all services
- Automated alerts for critical failures

## Testing Strategy

### Frontend Testing
- **Unit Tests**: Jest + React Testing Library for components
- **Integration Tests**: Cypress for user workflows
- **Accessibility Tests**: axe-core for WCAG compliance
- **Performance Tests**: Lighthouse CI for performance metrics

### Backend Testing
- **Unit Tests**: Jest for business logic
- **Integration Tests**: Supertest for API endpoints
- **Database Tests**: Test database with seed data
- **Load Tests**: Artillery for performance testing

### AI Service Testing
- **Model Tests**: Validation of AI model outputs
- **Performance Tests**: Response time and accuracy metrics
- **Integration Tests**: End-to-end AI workflow testing

### Test Data Management
- Synthetic test data generation
- Anonymized production data for testing
- Automated test data cleanup
- Separate test environments for different test types

## Security Considerations

### Authentication and Authorization
- University SSO integration (SAML 2.0/OAuth 2.0)
- JWT tokens with short expiration times
- Role-based access control (RBAC)
- Multi-factor authentication for admin users

### Data Protection
- Encryption at rest and in transit (TLS 1.3)
- Row-level security in PostgreSQL
- API rate limiting and DDoS protection
- Regular security audits and penetration testing

### File Security
- Virus scanning for uploaded files
- Digital watermarking for downloaded papers
- Access logging and audit trails
- Secure file storage with signed URLs

### Privacy Compliance
- GDPR compliance for data handling
- Data retention policies
- User consent management
- Right to data deletion

## Performance Optimization

### Caching Strategy
- CDN for static assets and PDF files
- Redis for session and query caching
- Browser caching with appropriate headers
- Database query optimization with indexes

### Database Optimization
- Proper indexing for search queries
- Connection pooling
- Read replicas for analytics queries
- Partitioning for large tables

### AI Service Optimization
- Model caching and warm-up strategies
- Batch processing for bulk operations
- Asynchronous processing for heavy tasks
- GPU acceleration for ML workloads

### Monitoring and Metrics
- Application Performance Monitoring (APM)
- Database performance metrics
- User experience metrics
- Business metrics and KPIs