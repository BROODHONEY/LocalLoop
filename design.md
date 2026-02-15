# Design Document: Civic Issue Reporting Platform

## Overview

The Civic Issue Reporting Platform is a comprehensive full-stack application consisting of a mobile-first web interface for citizens, an administrative dashboard, and a Node.js/Express backend hosted on Amazon EC2. The architecture leverages AWS services for AI capabilities (Rekognition for computer vision, Comprehend for NLP, Transcribe for speech-to-text, SageMaker for custom ML models), storage (S3 for images and audio, RDS PostgreSQL with PostGIS for geospatial analytics, DynamoDB for high-velocity issue data), caching (ElastiCache Redis for active complaints, translations, and Socket.io adapter), search (Elasticsearch for full-text search and analytics), and compute (EC2 for backend services).

The system follows an event-driven architecture with AWS SQS as the central message queue between the Citizen API and ML Pipeline. Issue submissions are queued in SQS to handle traffic spikes, then processed asynchronously through a comprehensive ML pipeline including priority classification, description generation, community analysis, sentiment analysis, confidence scoring, and image analysis. Custom ML models trained on Amazon SageMaker enhance duplicate detection, priority prediction, and department routing. Real-time updates are delivered through Socket.io WebSocket connections running on EC2 for status changes and community interactions. A reputation system tracks citizen contributions and moderates negative behavior to maintain community quality.

Key features include multilingual interface support via Google Translate API with translation caching, offline mode for draft reports, duplicate detection using ML-based similarity with SageMaker models, SLA tracking, complaint lifecycle state machine, comprehensive audit trail, CDN for static content delivery, and a public portal for community engagement.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Mobile[Mobile Web App<br/>Multilingual, Offline Mode]
        Admin[Admin Dashboard<br/>Predictive Analytics]
        Public[Public Portal]
    end
    
    subgraph "CDN Layer"
        CloudFront[Amazon CloudFront<br/>Static Content Delivery]
    end
    
    subgraph "Citizen API Layer - EC2"
        CitizenAPI[Citizen API]
        Auth[Authentication]
        RateLimit[Rate Limiting]
        DuplicateDetect[Duplicate Detection<br/>ML-based Similarity]
        SpeechToText[Speech-to-Text Handler]
    end
    
    subgraph "Message Queue"
        SQS[Amazon SQS<br/>App Processing Queue<br/>Handle Traffic Spikes]
    end
    
    subgraph "ML Pipeline - EC2"
        MLOrchestrator[ML Pipeline Orchestrator]
        PriorityClass[Priority Classification]
        DescGen[Description Generation]
        CommunityAnalysis[Community Analysis]
        SentimentAnalysis[Sentiment Analysis]
        ConfidenceScore[Confidence Scoring]
        ImagePipeline[Image Analysis Pipeline]
    end
    
    subgraph "Backend Layer - EC2"
        Express[Express.js REST API + Socket.io]
        SLATracker[SLA Tracking]
        StateMachine[Complaint Lifecycle<br/>State Machine]
        AuditTrail[Audit Trail]
        DeptMapping[Department Mapping Logic]
        NotificationSvc[Notification Service]
        ReputationEngine[Reputation Engine]
        Analytics[Analytics Engine]
    end
    
    subgraph "Admin API Layer - EC2"
        AdminAPI[Admin API]
        AdminAuth[Authentication & RBAC]
        BulkOps[Bulk Operations]
    end
    
    subgraph "AWS AI Services"
        Rekognition[AWS Rekognition<br/>Image Analysis]
        Comprehend[AWS Comprehend<br/>NLP & Sentiment]
        Transcribe[AWS Transcribe<br/>Speech-to-Text]
        SageMaker[AWS SageMaker<br/>Custom ML Models<br/>Duplicate Detection<br/>Priority Prediction]
    end
    
    subgraph "Cache Layer"
        Redis[Amazon ElastiCache Redis<br/>Active Complaints<br/>Hot Dashboard Queries<br/>Translations Cache]
    end
    
    subgraph "Search Layer"
        Elasticsearch[Amazon Elasticsearch<br/>Full-text Search<br/>Analytics Queries<br/>Complaint Indexing]
    end
    
    subgraph "Storage Layer"
        S3[Amazon S3<br/>Issue Images<br/>Resolution Proof<br/>Audio Files]
        DynamoDB[Amazon DynamoDB<br/>Complaints, Users<br/>Departments, Status History<br/>Audit Logs]
        RDS[Amazon RDS PostgreSQL<br/>+ PostGIS<br/>Geospatial Analytics]
    end
    
    subgraph "Notification Layer"
        Email[SendGrid/Nodemailer]
    end
    
    Mobile --> CloudFront
    Admin --> CloudFront
    Public --> CloudFront
    CloudFront --> CitizenAPI
    CloudFront --> AdminAPI
    CloudFront --> Express
    
    CitizenAPI --> Auth
    CitizenAPI --> RateLimit
    CitizenAPI --> DuplicateDetect
    CitizenAPI --> SpeechToText
    CitizenAPI --> SQS
    CitizenAPI --> Redis
    
    SpeechToText --> Transcribe
    DuplicateDetect --> Elasticsearch
    DuplicateDetect --> SageMaker
    
    SQS --> MLOrchestrator
    
    MLOrchestrator --> PriorityClass
    MLOrchestrator --> DescGen
    MLOrchestrator --> CommunityAnalysis
    MLOrchestrator --> SentimentAnalysis
    MLOrchestrator --> ConfidenceScore
    MLOrchestrator --> ImagePipeline
    
    ImagePipeline --> Rekognition
    PriorityClass --> Comprehend
    PriorityClass --> SageMaker
    SentimentAnalysis --> Comprehend
    
    MLOrchestrator --> Express
    
    Express --> SLATracker
    Express --> StateMachine
    Express --> AuditTrail
    Express --> DeptMapping
    Express --> NotificationSvc
    Express --> ReputationEngine
    Express --> Analytics
    Express --> Redis
    Express --> Elasticsearch
    
    AdminAPI --> AdminAuth
    AdminAPI --> BulkOps
    AdminAPI --> Express
    
    Express --> S3
    Express --> DynamoDB
    Express --> RDS
    
    NotificationSvc --> Email
    
    Analytics --> Elasticsearch
    Analytics --> Redis
```

### Technology Stack

**Frontend:**
- React with TypeScript for both mobile and admin interfaces
- Leaflet.js for map visualization
- Progressive Web App (PWA) for mobile-first experience with offline support
- Socket.io client for real-time updates
- Google Translate API for multilingual interface support
- IndexedDB for offline draft storage

**Backend:**
- Node.js with Express.js for REST API
- Socket.io for WebSocket real-time communication
- TypeScript for type safety
- AWS Cognito for authentication and user management
- Hosted on Amazon EC2 instances
- Bull or BullMQ for job queue management

**AWS Services:**
- Amazon EC2 for backend application hosting
- Amazon S3 for image and audio storage with pre-signed URLs
- Amazon SQS for message queue between Citizen API and ML Pipeline
- Amazon ElastiCache (Redis) for caching active complaints, hot queries, translations, and Socket.io adapter
- Amazon Elasticsearch Service for full-text search and analytics
- Amazon Rekognition for image classification and quality assessment
- Amazon Comprehend for NLP analysis and sentiment detection
- Amazon Transcribe for speech-to-text conversion
- Amazon SageMaker for custom ML model training and deployment
- Amazon Cognito for user authentication and management
- Amazon DynamoDB for high-velocity issue data and real-time queries
- Amazon RDS PostgreSQL with PostGIS extension for geospatial analytics
- Amazon CloudFront for CDN and static content delivery

**Notifications:**
- SendGrid or Nodemailer for email notifications

**Translation:**
- Google Translate API for multilingual support

**Infrastructure:**
- Amazon EC2 with Auto Scaling for application servers
- Application Load Balancer for traffic distribution
- Environment-based configuration

### Data Flow

1. **Issue Submission Flow:**
   - Citizen captures photo/audio → uploads to S3 via pre-signed URL
   - If audio provided → Speech-to-Text Handler converts to text using Amazon Transcribe
   - Citizen submits form → Citizen API on EC2 → Authentication & Rate Limiting
   - Duplicate Detection service checks for similar issues using Elasticsearch
   - If offline → Draft stored in IndexedDB, synced when online
   - Issue queued to Amazon SQS for async processing
   - Immediate response returned to citizen with issue ID
   - Issue data cached in Redis for fast retrieval

2. **ML Processing Flow (via SQS):**
   - ML Pipeline Orchestrator consumes message from SQS
   - Parallel processing:
     - Image Analysis Pipeline: Rekognition for issue type detection, quality assessment, object detection
     - Priority Classification: Comprehend for urgency analysis
     - Description Generation: Generate detailed description from image + text
     - Community Analysis: Analyze similar issues in area
     - Sentiment Analysis: Comprehend for sentiment detection
     - Confidence Scoring: Calculate confidence in classifications
   - Results aggregated and stored in DynamoDB
   - Issue indexed in Elasticsearch for search
   - Priority Calculator triggered with ML results
   - Department Mapping Logic assigns department
   - State Machine transitions status to "Assigned"
   - SLA Tracker initialized for the issue
   - Notification sent via SendGrid/Nodemailer
   - Audit Trail records all actions

3. **Real-Time Update Flow:**
   - Status changes trigger Socket.io broadcast from EC2 to connected clients
   - Connected clients receive updates instantly via WebSocket
   - Redis cache updated with new status
   - Elasticsearch index updated
   - Fallback to polling for disconnected clients

4. **Search and Analytics Flow:**
   - Search queries → Elasticsearch for full-text search
   - Hot queries cached in Redis
   - Analytics queries → Elasticsearch for aggregations
   - Geospatial analytics → RDS PostgreSQL with PostGIS
   - Dashboard queries check Redis cache first
   - Predictive analytics use historical data from Elasticsearch

5. **Multilingual Flow:**
   - User selects language → Google Translate API translates interface
   - Translations cached in Redis for fast access
   - Speech-to-text always translates to English for processing
   - Responses translated to user's preferred language via Google Translate API

6. **Offline Mode Flow:**
   - Draft reports stored in IndexedDB
   - Photos stored as base64 in IndexedDB
   - When online, drafts synced to backend
   - Photos uploaded to S3, drafts submitted to SQS

## Components and Interfaces

### 1. Mobile Web Application

**Responsibilities:**
- Capture photos using device camera
- Record audio for voice-based issue reporting
- Obtain GPS coordinates via browser geolocation API
- Submit issue reports with photo/audio, location, and description
- Support multilingual interface via Google Translate API
- Store draft reports offline in IndexedDB
- Sync drafts when connection restored
- Display user's submitted issues with current status
- Show community feed of nearby issues
- Enable commenting, voting, and reporting on issues
- Real-time updates via Socket.io WebSocket

**Key Interfaces:**

```typescript
interface IssueSubmissionForm {
  photo?: File;
  audio?: File;
  location: GeoCoordinates;
  description: string;
  manualCategory?: IssueCategory;
  language: string; // User's preferred language
}

interface OfflineDraft {
  draftId: string;
  photo?: string; // base64 encoded
  audio?: string; // base64 encoded
  location: GeoCoordinates;
  description: string;
  manualCategory?: IssueCategory;
  createdAt: Date;
  synced: boolean;
}

interface GeoCoordinates {
  latitude: number;
  longitude: number;
  accuracy: number;
}

interface IssueReport {
  id: string;
  citizenId: string;
  photoUrl?: string;
  audioUrl?: string;
  transcribedText?: string;
  location: GeoCoordinates;
  description: string;
  aiPredictedCategory: IssueCategory;
  aiConfidence: number;
  manualCategory?: IssueCategory;
  urgencyScore: number;
  priorityScore: number;
  assignedDepartment: Department;
  status: IssueStatus;
  createdAt: Date;
  updatedAt: Date;
  upvotes: number;
  downvotes: number;
  slaDeadline?: Date;
  isDuplicate: boolean;
  duplicateOfId?: string;
  similarityScore?: number;
}

type IssueCategory = 'pothole' | 'garbage' | 'streetlight' | 'graffiti' | 'other';
type IssueStatus = 'submitted' | 'assigned' | 'in_progress' | 'resolved' | 'closed';
type Department = 'roads' | 'sanitation' | 'utilities' | 'parks' | 'general';
```

### 2. Admin Dashboard

**Responsibilities:**
- Display all issues on an interactive map
- Filter issues by status, department, category, date range
- View AI-generated tags and confidence scores
- Manually override department assignments
- Update issue status
- Perform bulk operations (mass updates, bulk status changes)
- View analytics: issue type frequency, density heat maps, resolution times
- View predictive analytics: forecasted issue hotspots, trend predictions
- View department performance metrics
- Manage community announcements
- View SLA compliance reports

**Key Interfaces:**

```typescript
interface MapViewConfig {
  center: GeoCoordinates;
  zoom: number;
  filters: IssueFilters;
}

interface IssueFilters {
  status?: IssueStatus[];
  department?: Department[];
  category?: IssueCategory[];
  dateRange?: DateRange;
  priorityMin?: number;
  slaStatus?: 'on_track' | 'at_risk' | 'breached';
}

interface BulkOperation {
  operationType: 'status_update' | 'department_reassign' | 'priority_adjust';
  issueIds: string[];
  newValue: any;
  reason: string;
  performedBy: string;
}

interface AnalyticsSummary {
  topIssueTypes: Array<{ category: IssueCategory; count: number }>;
  highDensityZones: Array<{ center: GeoCoordinates; radius: number; count: number }>;
  avgResolutionTime: Map<IssueCategory, number>;
  avgResolutionTimeByDept: Map<Department, number>;
  trendData: Array<{ date: Date; count: number }>;
  slaCompliance: Map<Department, number>; // Percentage
  predictedHotspots: Array<{ location: GeoCoordinates; predictedCount: number; confidence: number }>;
}

interface DepartmentPerformance {
  department: Department;
  totalIssues: number;
  resolvedIssues: number;
  avgResolutionTime: number;
  slaCompliance: number;
  citizenSatisfaction: number;
}
```

### 3. Express.js REST API

**Responsibilities:**
- Handle HTTP requests for issue CRUD operations
- Authenticate users via JWT tokens
- Validate request payloads
- Route requests to appropriate service handlers
- Manage Socket.io WebSocket connections
- Broadcast real-time updates to connected clients

**Key Endpoints:**

```typescript
// Authentication
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh

// Issues
POST   /api/issues              // Submit new issue
GET    /api/issues              // List issues (with filters)
GET    /api/issues/:id          // Get issue details
PATCH  /api/issues/:id/status   // Update status (admin only)
PATCH  /api/issues/:id/department // Override department (admin only)
GET    /api/issues/:id/similar  // Get similar issues (duplicate detection)
POST   /api/issues/drafts       // Save draft offline
GET    /api/issues/drafts       // Get user's drafts
DELETE /api/issues/drafts/:id   // Delete draft after sync

// Speech-to-Text
POST   /api/speech/transcribe   // Transcribe audio to text

// Community
POST   /api/issues/:id/comments // Add comment
POST   /api/issues/:id/vote     // Upvote/downvote
POST   /api/issues/:id/report   // Report inappropriate content

// Search
GET    /api/search              // Full-text search via Elasticsearch
GET    /api/search/suggestions  // Search suggestions

// Analytics (admin only)
GET    /api/analytics/summary
GET    /api/analytics/trends
GET    /api/analytics/heatmap
GET    /api/analytics/predictive // Predictive analytics
GET    /api/analytics/sla       // SLA compliance reports
GET    /api/analytics/department-performance // Department metrics

// Reputation
GET    /api/users/:userId/reputation    // Get user reputation details
GET    /api/users/:userId/badges        // Get user badges
GET    /api/leaderboard                 // Get top users by reputation
GET    /api/users/:userId/reputation-history // Get reputation event history

// Admin Operations
POST   /api/admin/bulk-update   // Bulk operations (admin only)
GET    /api/admin/audit-trail   // View audit trail (admin only)
POST   /api/admin/announcements // Create community announcement (admin only)

// SLA Management
GET    /api/sla/status          // Get SLA status for issues
GET    /api/sla/breaches        // Get SLA breaches (admin only)

// Translations
GET    /api/translations/:lang  // Get translations for language (cached in Redis)

// Image Upload
POST   /api/upload/presigned-url    // Get S3 pre-signed URL for client-side upload
```

**Authentication Middleware:**
```typescript
import { CognitoJwtVerifier } from 'aws-jwt-verify';

// Create Cognito JWT verifier
const verifier = CognitoJwtVerifier.create({
  userPoolId: process.env.COGNITO_USER_POOL_ID,
  tokenUse: 'access',
  clientId: process.env.COGNITO_CLIENT_ID,
});

interface CognitoPayload {
  sub: string;                    // User ID
  'cognito:groups'?: string[];    // User groups (citizen, administrator)
  email: string;
  email_verified: boolean;
  iat: number;
  exp: number;
}

async function authenticateCognito(req: Request, res: Response, next: NextFunction): Promise<void> {
  try {
    const token = req.headers.authorization?.replace('Bearer ', '');
    
    if (!token) {
      return res.status(401).json({ error: 'No token provided' });
    }
    
    // Verify JWT token with Cognito
    const payload = await verifier.verify(token) as CognitoPayload;
    
    // Attach user info to request
    req.user = {
      userId: payload.sub,
      email: payload.email,
      role: payload['cognito:groups']?.includes('administrators') ? 'administrator' : 'citizen',
    };
    
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Invalid token' });
  }
}

function requireAdmin(req: Request, res: Response, next: NextFunction): void {
  if (req.user?.role !== 'administrator') {
    return res.status(403).json({ error: 'Administrator access required' });
  }
  next();
}
```

### 4. Issue Submission Handler

**Responsibilities:**
- Validate incoming issue submissions
- Generate unique issue IDs
- Check for duplicate issues using Elasticsearch
- Store initial Issue_Report in DynamoDB
- Queue message to Amazon SQS for async ML processing
- Cache issue in Redis for fast retrieval
- Return submission confirmation to client

**Input:**
```typescript
interface SubmissionRequest {
  citizenId: string;
  photoUrl?: string;           // S3 URL after client-side upload
  audioUrl?: string;           // S3 URL for audio file
  transcribedText?: string;    // From speech-to-text
  location: GeoCoordinates;
  description: string;
  manualCategory?: IssueCategory;
  language: string;
}
```

**Output:**
```typescript
interface SubmissionResponse {
  issueId: string;
  status: 'submitted';
  message: string;
  isDuplicate: boolean;
  similarIssues?: Array<{ issueId: string; similarityScore: number }>;
}
```

**Implementation:**
```typescript
async function handleIssueSubmission(req: SubmissionRequest): Promise<SubmissionResponse> {
  // 1. Validate input
  // 2. Check for duplicates using Elasticsearch
  const similarIssues = await checkForDuplicates(req.description, req.location);
  
  // 3. Generate unique ID
  const issueId = generateUUID();
  
  // 4. Create Issue_Report in DynamoDB
  await createIssueInDynamoDB(issueId, req);
  
  // 5. Cache in Redis for fast retrieval
  await cacheIssueInRedis(issueId, req);
  
  // 6. Queue to SQS for ML processing (don't wait)
  await queueToSQS({
    issueId,
    photoUrl: req.photoUrl,
    audioUrl: req.audioUrl,
    description: req.description,
    location: req.location,
  });
  
  // 7. Return confirmation immediately
  return {
    issueId,
    status: 'submitted',
    message: 'Issue submitted successfully',
    isDuplicate: similarIssues.length > 0,
    similarIssues: similarIssues.slice(0, 3), // Top 3 similar
  };
}
```

### 5. Speech-to-Text Handler

**Responsibilities:**
- Accept audio file uploads
- Invoke Amazon Transcribe for speech-to-text conversion
- Translate transcribed text to English for processing
- Return transcribed text to client
- Cache transcriptions in Redis

**AWS Transcribe Integration:**
```typescript
import { TranscribeClient, StartTranscriptionJobCommand, GetTranscriptionJobCommand } from '@aws-sdk/client-transcribe';

const transcribeClient = new TranscribeClient({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

async function transcribeAudio(audioS3Url: string, language: string = 'en-US'): Promise<string> {
  const jobName = `transcribe-${Date.now()}`;
  
  // Start transcription job
  await transcribeClient.send(new StartTranscriptionJobCommand({
    TranscriptionJobName: jobName,
    LanguageCode: language,
    Media: { MediaFileUri: audioS3Url },
    OutputBucketName: process.env.S3_BUCKET_NAME,
  }));
  
  // Poll for completion
  let transcriptionJob;
  do {
    await sleep(2000);
    const response = await transcribeClient.send(new GetTranscriptionJobCommand({
      TranscriptionJobName: jobName,
    }));
    transcriptionJob = response.TranscriptionJob;
  } while (transcriptionJob?.TranscriptionJobStatus === 'IN_PROGRESS');
  
  if (transcriptionJob?.TranscriptionJobStatus === 'COMPLETED') {
    // Fetch transcript from S3
    const transcriptUrl = transcriptionJob.Transcript?.TranscriptFileUri;
    const transcript = await fetchTranscriptFromS3(transcriptUrl);
    
    // Cache in Redis
    await cacheTranscription(audioS3Url, transcript);
    
    return transcript;
  }
  
  throw new Error('Transcription failed');
}
```

### 6. Duplicate Detection Service

**Responsibilities:**
- Check for similar issues using Elasticsearch and SageMaker
- Calculate similarity scores based on description and location
- Return list of potential duplicates
- Use ML-based similarity (semantic search + custom SageMaker model)

**Elasticsearch + SageMaker Integration:**
```typescript
import { Client } from '@elastic/elasticsearch';

const esClient = new Client({
  node: process.env.ELASTICSEARCH_URL,
  auth: {
    username: process.env.ELASTICSEARCH_USER,
    password: process.env.ELASTICSEARCH_PASSWORD,
  },
});

async function checkForDuplicates(
  description: string,
  location: GeoCoordinates,
  threshold: number = 0.7
): Promise<Array<{ issueId: string; similarityScore: number }>> {
  // Step 1: Use Elasticsearch for initial candidate retrieval
  const candidates = await esClient.search({
    index: 'issues',
    body: {
      query: {
        bool: {
          must: [
            {
              more_like_this: {
                fields: ['description', 'transcribedText'],
                like: description,
                min_term_freq: 1,
                min_doc_freq: 1,
              },
            },
          ],
          filter: [
            {
              geo_distance: {
                distance: '500m', // Within 500 meters
                location: {
                  lat: location.latitude,
                  lon: location.longitude,
                },
              },
            },
          ],
        },
      },
      size: 20, // Get top 20 candidates
    },
  });
  
  const candidateIssues = candidates.hits.hits.map((hit: any) => hit._source);
  
  // Step 2: Use SageMaker model for precise duplicate detection
  const sagemakerResult = await invokeDuplicateDetectionModel(description, location);
  
  // Step 3: Combine results
  const duplicates = sagemakerResult.similarIssueIds
    .map(issueId => {
      const candidate = candidateIssues.find(c => c.issueId === issueId);
      return candidate ? {
        issueId,
        similarityScore: sagemakerResult.confidence,
      } : null;
    })
    .filter(d => d !== null && d.similarityScore >= threshold);
  
  return duplicates;
}
```

### 7. Amazon SQS Queue Handler

**Responsibilities:**
- Queue issue submissions for async ML processing
- Handle traffic spikes by buffering requests
- Ensure reliable message delivery
- Support message retry on failure

**SQS Integration:**
```typescript
import { SQSClient, SendMessageCommand, ReceiveMessageCommand, DeleteMessageCommand } from '@aws-sdk/client-sqs';

const sqsClient = new SQSClient({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

const QUEUE_URL = process.env.SQS_QUEUE_URL;

async function queueToSQS(message: any): Promise<void> {
  await sqsClient.send(new SendMessageCommand({
    QueueUrl: QUEUE_URL,
    MessageBody: JSON.stringify(message),
    MessageAttributes: {
      issueId: {
        DataType: 'String',
        StringValue: message.issueId,
      },
    },
  }));
}

async function consumeFromSQS(): Promise<any[]> {
  const response = await sqsClient.send(new ReceiveMessageCommand({
    QueueUrl: QUEUE_URL,
    MaxNumberOfMessages: 10,
    WaitTimeSeconds: 20, // Long polling
    VisibilityTimeout: 300, // 5 minutes to process
  }));
  
  return response.Messages || [];
}

async function deleteFromSQS(receiptHandle: string): Promise<void> {
  await sqsClient.send(new DeleteMessageCommand({
    QueueUrl: QUEUE_URL,
    ReceiptHandle: receiptHandle,
  }));
}
```

### 8. ML Pipeline Orchestrator

**Responsibilities:**
- Consume messages from Amazon SQS
- Orchestrate parallel ML processing tasks
- Aggregate results from all ML components
- Update DynamoDB with ML results
- Index in Elasticsearch
- Trigger downstream processes (priority calculation, routing)

**Implementation:**
```typescript
async function processMLPipeline(message: any): Promise<void> {
  const { issueId, photoUrl, audioUrl, description, location } = message;
  
  try {
    // Parallel ML processing
    const [
      imageAnalysis,
      priorityClass,
      generatedDesc,
      communityAnalysis,
      sentimentAnalysis,
      confidenceScore,
    ] = await Promise.all([
      photoUrl ? analyzeImage(photoUrl) : null,
      classifyPriority(description, location),
      generateDescription(photoUrl, description),
      analyzeCommunity(location),
      analyzeSentiment(description),
      calculateConfidence(description, photoUrl),
    ]);
    
    // Aggregate results
    const mlResults = {
      issueId,
      imageAnalysis,
      priorityClass,
      generatedDescription: generatedDesc,
      communityAnalysis,
      sentimentAnalysis,
      confidenceScore,
      processedAt: new Date(),
    };
    
    // Update DynamoDB
    await updateIssueWithMLResults(issueId, mlResults);
    
    // Index in Elasticsearch
    await indexIssueInElasticsearch(issueId, mlResults);
    
    // Trigger priority calculation
    await calculatePriority(issueId);
    
    // Trigger routing
    await routeIssue(issueId);
    
  } catch (error) {
    console.error(`ML Pipeline failed for issue ${issueId}:`, error);
    // Message will be retried by SQS
    throw error;
  }
}

// ML Pipeline worker
async function startMLPipelineWorker(): Promise<void> {
  while (true) {
    const messages = await consumeFromSQS();
    
    for (const message of messages) {
      try {
        const body = JSON.parse(message.Body);
        await processMLPipeline(body);
        await deleteFromSQS(message.ReceiptHandle);
      } catch (error) {
        console.error('Failed to process message:', error);
        // Message will be retried
      }
    }
  }
}
```

### 9. Image Analysis Pipeline

**Responsibilities:**
- Auto-detect issue type from photos using Rekognition
- Assess image quality
- Perform object detection
- Extract visual features
- Return structured analysis results

**Implementation:**
```typescript
interface ImageAnalysisResult {
  detectedIssueType: IssueCategory;
  confidence: number;
  qualityScore: number;
  detectedObjects: Array<{ name: string; confidence: number }>;
  visualFeatures: string[];
}

async function analyzeImage(photoUrl: string): Promise<ImageAnalysisResult> {
  // Detect labels for issue type
  const labels = await rekognitionClient.send(new DetectLabelsCommand({
    Image: { S3Object: { Bucket: process.env.S3_BUCKET_NAME, Name: extractS3Key(photoUrl) } },
    MaxLabels: 20,
    MinConfidence: 70,
  }));
  
  // Assess image quality
  const qualityScore = assessImageQuality(labels.Labels);
  
  // Map labels to issue category
  const { category, confidence } = mapLabelsToCategory(labels.Labels);
  
  // Extract detected objects
  const detectedObjects = labels.Labels.map(label => ({
    name: label.Name,
    confidence: label.Confidence / 100,
  }));
  
  // Extract visual features
  const visualFeatures = extractVisualFeatures(labels.Labels);
  
  return {
    detectedIssueType: category,
    confidence,
    qualityScore,
    detectedObjects,
    visualFeatures,
  };
}

function assessImageQuality(labels: any[]): number {
  // Quality based on number of detected objects and confidence
  const avgConfidence = labels.reduce((sum, l) => sum + l.Confidence, 0) / labels.length;
  const objectCount = labels.length;
  
  // Higher quality if more objects detected with high confidence
  return Math.min(1.0, (avgConfidence / 100) * (objectCount / 10));
}
```

### 10. Redis Cache Layer

**Responsibilities:**
- Cache active complaints for fast retrieval
- Cache hot dashboard queries
- Cache translations for multilingual support
- Implement TTL for cache expiration
- Support cache invalidation on updates

**Redis Integration:**
```typescript
import { createClient } from 'redis';

const redisClient = createClient({
  url: process.env.REDIS_URL,
  password: process.env.REDIS_PASSWORD,
});

await redisClient.connect();

// Cache active complaints
async function cacheIssueInRedis(issueId: string, issue: any): Promise<void> {
  await redisClient.setEx(
    `issue:${issueId}`,
    3600, // 1 hour TTL
    JSON.stringify(issue)
  );
}

async function getIssueFromCache(issueId: string): Promise<any | null> {
  const cached = await redisClient.get(`issue:${issueId}`);
  return cached ? JSON.parse(cached) : null;
}

// Cache hot dashboard queries
async function cacheDashboardQuery(queryKey: string, result: any): Promise<void> {
  await redisClient.setEx(
    `dashboard:${queryKey}`,
    300, // 5 minutes TTL
    JSON.stringify(result)
  );
}

// Cache translations
async function cacheTranslations(language: string, translations: any): Promise<void> {
  await redisClient.setEx(
    `translations:${language}`,
    86400, // 24 hours TTL
    JSON.stringify(translations)
  );
}

async function getTranslationsFromCache(language: string): Promise<any | null> {
  const cached = await redisClient.get(`translations:${language}`);
  return cached ? JSON.parse(cached) : null;
}

// Invalidate cache on update
async function invalidateIssueCache(issueId: string): Promise<void> {
  await redisClient.del(`issue:${issueId}`);
}
```

### 11. Elasticsearch Integration

**Responsibilities:**
- Index all issues for full-text search
- Support complex search queries
- Provide search suggestions
- Enable analytics queries
- Support geospatial search

**Implementation:**
```typescript
// Index issue in Elasticsearch
async function indexIssueInElasticsearch(issueId: string, issue: any): Promise<void> {
  await esClient.index({
    index: 'issues',
    id: issueId,
    body: {
      issueId,
      description: issue.description,
      transcribedText: issue.transcribedText,
      category: issue.aiPredictedCategory,
      status: issue.status,
      location: {
        lat: issue.location.latitude,
        lon: issue.location.longitude,
      },
      createdAt: issue.createdAt,
      priorityScore: issue.priorityScore,
      department: issue.assignedDepartment,
    },
  });
}

// Full-text search
async function searchIssues(query: string, filters: any): Promise<any[]> {
  const response = await esClient.search({
    index: 'issues',
    body: {
      query: {
        bool: {
          must: [
            {
              multi_match: {
                query,
                fields: ['description^2', 'transcribedText', 'category'],
                fuzziness: 'AUTO',
              },
            },
          ],
          filter: buildElasticsearchFilters(filters),
        },
      },
      sort: [{ priorityScore: 'desc' }, { createdAt: 'desc' }],
    },
  });
  
  return response.hits.hits.map((hit: any) => hit._source);
}

// Search suggestions
async function getSearchSuggestions(prefix: string): Promise<string[]> {
  const response = await esClient.search({
    index: 'issues',
    body: {
      suggest: {
        suggestions: {
          prefix,
          completion: {
            field: 'description.suggest',
            size: 5,
          },
        },
      },
    },
  });
  
  return response.suggest.suggestions[0].options.map((opt: any) => opt.text);
}
```

### 12. SLA Tracking Service

**Responsibilities:**
- Initialize SLA deadlines when issues are assigned
- Track SLA status (on_track, at_risk, breached)
- Send alerts for at-risk and breached SLAs
- Generate SLA compliance reports

**Implementation:**
```typescript
interface SLAConfig {
  [key: string]: number; // Category -> hours
}

const SLA_DEADLINES: SLAConfig = {
  pothole: 48,      // 48 hours
  garbage: 24,      // 24 hours
  streetlight: 72,  // 72 hours
  graffiti: 96,     // 96 hours
  other: 120,       // 120 hours
};

async function initializeSLA(issueId: string, category: IssueCategory): Promise<void> {
  const deadlineHours = SLA_DEADLINES[category] || 120;
  const deadline = new Date(Date.now() + deadlineHours * 60 * 60 * 1000);
  
  await updateIssueSLA(issueId, {
    slaDeadline: deadline,
    slaStatus: 'on_track',
  });
}

async function checkSLAStatus(issueId: string): Promise<string> {
  const issue = await getIssue(issueId);
  
  if (!issue.slaDeadline || issue.status === 'resolved' || issue.status === 'closed') {
    return 'completed';
  }
  
  const now = Date.now();
  const deadline = new Date(issue.slaDeadline).getTime();
  const timeRemaining = deadline - now;
  const totalTime = deadline - new Date(issue.createdAt).getTime();
  
  if (timeRemaining < 0) {
    return 'breached';
  } else if (timeRemaining < totalTime * 0.2) {
    return 'at_risk';
  } else {
    return 'on_track';
  }
}

// Background job to check SLAs
async function monitorSLAs(): Promise<void> {
  const activeIssues = await getActiveIssues();
  
  for (const issue of activeIssues) {
    const status = await checkSLAStatus(issue.issueId);
    
    if (status !== issue.slaStatus) {
      await updateIssueSLA(issue.issueId, { slaStatus: status });
      
      if (status === 'at_risk' || status === 'breached') {
        await sendSLAAlert(issue, status);
      }
    }
  }
}
```

### 13. State Machine for Complaint Lifecycle

**Responsibilities:**
- Manage issue status transitions
- Enforce valid state transitions
- Trigger actions on state changes
- Log all state transitions in audit trail

**Implementation:**
```typescript
interface StateMachine {
  currentState: IssueStatus;
  allowedTransitions: Map<IssueStatus, IssueStatus[]>;
}

const ISSUE_STATE_MACHINE: Map<IssueStatus, IssueStatus[]> = new Map([
  ['submitted', ['assigned']],
  ['assigned', ['in_progress', 'submitted']],
  ['in_progress', ['resolved', 'assigned']],
  ['resolved', ['closed', 'in_progress']],
  ['closed', ['in_progress']],
]);

async function transitionIssueState(
  issueId: string,
  newState: IssueStatus,
  performedBy: string,
  reason?: string
): Promise<void> {
  const issue = await getIssue(issueId);
  
  // Validate transition
  const allowedStates = ISSUE_STATE_MACHINE.get(issue.status);
  if (!allowedStates?.includes(newState)) {
    throw new Error(`Invalid state transition from ${issue.status} to ${newState}`);
  }
  
  // Update status
  await updateIssueStatus(issueId, newState);
  
  // Log in audit trail
  await logAuditEvent({
    issueId,
    eventType: 'status_change',
    oldValue: issue.status,
    newValue: newState,
    performedBy,
    reason,
    timestamp: new Date(),
  });
  
  // Trigger actions based on new state
  await triggerStateActions(issueId, newState);
}

async function triggerStateActions(issueId: string, newState: IssueStatus): Promise<void> {
  switch (newState) {
    case 'assigned':
      await sendAssignmentNotification(issueId);
      await initializeSLA(issueId, (await getIssue(issueId)).aiPredictedCategory);
      break;
    case 'in_progress':
      await sendProgressNotification(issueId);
      break;
    case 'resolved':
      await sendResolutionNotification(issueId);
      await updateReputationForResolution(issueId);
      break;
    case 'closed':
      await sendClosureNotification(issueId);
      break;
  }
}
```

### 14. Audit Trail Service

**Responsibilities:**
- Track all changes to issues
- Log user actions
- Record system events
- Support audit queries and reports
- Ensure immutability of audit logs

**Implementation:**
```typescript
interface AuditEvent {
  eventId: string;
  issueId?: string;
  userId?: string;
  eventType: 'status_change' | 'department_change' | 'bulk_update' | 'comment_added' | 'vote_cast';
  oldValue?: any;
  newValue?: any;
  performedBy: string;
  reason?: string;
  timestamp: Date;
  ipAddress?: string;
  userAgent?: string;
}

async function logAuditEvent(event: Omit<AuditEvent, 'eventId'>): Promise<void> {
  const eventId = generateUUID();
  
  // Store in DynamoDB (immutable)
  await dynamoDBClient.send(new PutItemCommand({
    TableName: 'AuditTrail',
    Item: marshall({
      eventId,
      ...event,
      timestamp: event.timestamp.toISOString(),
    }),
  }));
  
  // Also index in Elasticsearch for querying
  await esClient.index({
    index: 'audit-trail',
    id: eventId,
    body: {
      eventId,
      ...event,
    },
  });
}

async function getAuditTrail(issueId: string): Promise<AuditEvent[]> {
  const response = await esClient.search({
    index: 'audit-trail',
    body: {
      query: {
        term: { issueId },
      },
      sort: [{ timestamp: 'desc' }],
    },
  });
  
  return response.hits.hits.map((hit: any) => hit._source);
}
```

### 15. Bulk Operations Handler

**Responsibilities:**
- Handle mass updates to multiple issues
- Support bulk status changes
- Support bulk department reassignments
- Validate permissions for bulk operations
- Log all bulk operations in audit trail

**Implementation:**
```typescript
async function performBulkOperation(operation: BulkOperation, performedBy: string): Promise<void> {
  // Validate admin permissions
  const user = await getUser(performedBy);
  if (user.role !== 'administrator') {
    throw new Error('Unauthorized: Only administrators can perform bulk operations');
  }
  
  // Validate operation
  if (operation.issueIds.length === 0) {
    throw new Error('No issues specified for bulk operation');
  }
  
  if (operation.issueIds.length > 100) {
    throw new Error('Bulk operations limited to 100 issues at a time');
  }
  
  // Perform operation
  switch (operation.operationType) {
    case 'status_update':
      await bulkStatusUpdate(operation.issueIds, operation.newValue, performedBy, operation.reason);
      break;
    case 'department_reassign':
      await bulkDepartmentReassign(operation.issueIds, operation.newValue, performedBy, operation.reason);
      break;
    case 'priority_adjust':
      await bulkPriorityAdjust(operation.issueIds, operation.newValue, performedBy, operation.reason);
      break;
    default:
      throw new Error(`Unknown operation type: ${operation.operationType}`);
  }
  
  // Log bulk operation
  await logAuditEvent({
    eventType: 'bulk_update',
    newValue: {
      operationType: operation.operationType,
      issueCount: operation.issueIds.length,
      newValue: operation.newValue,
    },
    performedBy,
    reason: operation.reason,
    timestamp: new Date(),
  });
}

async function bulkStatusUpdate(
  issueIds: string[],
  newStatus: IssueStatus,
  performedBy: string,
  reason?: string
): Promise<void> {
  for (const issueId of issueIds) {
    try {
      await transitionIssueState(issueId, newStatus, performedBy, reason);
    } catch (error) {
      console.error(`Failed to update issue ${issueId}:`, error);
      // Continue with other issues
    }
  }
}
```

### 16. Priority Classification (ML Component)

**Responsibilities:**
- Classify issue priority based on description and context
- Use NLP to extract urgency indicators
- Use SageMaker custom model for priority prediction
- Consider historical data for similar issues
- Return priority classification with confidence

**Implementation:**
```typescript
async function classifyPriority(description: string, location: GeoCoordinates): Promise<any> {
  // Use Comprehend for sentiment and entity extraction
  const sentiment = await comprehendClient.send(new DetectSentimentCommand({
    Text: description,
    LanguageCode: 'en',
  }));
  
  const entities = await comprehendClient.send(new DetectEntitiesCommand({
    Text: description,
    LanguageCode: 'en',
  }));
  
  // Extract urgency keywords
  const urgencyKeywords = ['urgent', 'emergency', 'dangerous', 'hazard', 'broken', 'immediate'];
  const hasUrgency = urgencyKeywords.some(keyword => description.toLowerCase().includes(keyword));
  
  // Calculate base urgency score
  let urgencyScore = 3; // Default medium
  
  if (hasUrgency || sentiment.Sentiment === 'NEGATIVE') {
    urgencyScore = 5; // High
  } else if (sentiment.Sentiment === 'POSITIVE') {
    urgencyScore = 2; // Low
  }
  
  // Use SageMaker model for enhanced priority prediction
  const sagemakerPrediction = await invokePriorityPredictionModel(
    description,
    'other', // Will be updated after category detection
    location
  );
  
  // Combine rule-based and ML-based predictions
  const finalUrgencyScore = Math.round((urgencyScore + sagemakerPrediction.predictedPriority) / 2);
  
  return {
    urgencyScore: finalUrgencyScore,
    sentiment: sentiment.Sentiment,
    entities: entities.Entities,
    confidence: sagemakerPrediction.confidence,
    mlPredictedPriority: sagemakerPrediction.predictedPriority,
  };
}
```

### 17. Description Generation (ML Component)

**Responsibilities:**
- Generate detailed descriptions from images and text
- Enhance user-provided descriptions
- Extract key details from visual analysis
- Return enhanced description

**Implementation:**
```typescript
async function generateDescription(photoUrl: string | undefined, userDescription: string): Promise<string> {
  if (!photoUrl) {
    return userDescription;
  }
  
  // Get image analysis
  const imageAnalysis = await analyzeImage(photoUrl);
  
  // Extract key objects
  const objects = imageAnalysis.detectedObjects
    .filter(obj => obj.confidence > 0.8)
    .map(obj => obj.name)
    .join(', ');
  
  // Generate enhanced description
  const enhanced = `${userDescription}\n\nDetected in image: ${objects}`;
  
  return enhanced;
}
```

### 18. Community Analysis (ML Component)

**Responsibilities:**
- Analyze similar issues in the area
- Identify patterns and trends
- Calculate community impact score
- Return community context

**Implementation:**
```typescript
async function analyzeCommunity(location: GeoCoordinates): Promise<any> {
  // Query nearby issues from Elasticsearch
  const nearbyIssues = await esClient.search({
    index: 'issues',
    body: {
      query: {
        geo_distance: {
          distance: '1km',
          location: {
            lat: location.latitude,
            lon: location.longitude,
          },
        },
      },
      size: 100,
    },
  });
  
  const issues = nearbyIssues.hits.hits.map((hit: any) => hit._source);
  
  // Calculate community impact
  const categoryCount = issues.reduce((acc, issue) => {
    acc[issue.category] = (acc[issue.category] || 0) + 1;
    return acc;
  }, {});
  
  const totalIssues = issues.length;
  const avgPriority = issues.reduce((sum, issue) => sum + issue.priorityScore, 0) / totalIssues;
  
  return {
    nearbyIssueCount: totalIssues,
    categoryDistribution: categoryCount,
    avgPriority,
    communityImpactScore: Math.min(100, totalIssues * 5), // Scale to 0-100
  };
}
```

### 19. Confidence Scoring (ML Component)

**Responsibilities:**
- Calculate overall confidence in ML predictions
- Combine confidence from multiple ML components
- Flag low-confidence predictions for manual review
- Return confidence score

**Implementation:**
```typescript
async function calculateConfidence(description: string, photoUrl: string | undefined): Promise<number> {
  let confidenceScores: number[] = [];
  
  // Image analysis confidence
  if (photoUrl) {
    const imageAnalysis = await analyzeImage(photoUrl);
    confidenceScores.push(imageAnalysis.confidence);
  }
  
  // NLP confidence
  const sentiment = await comprehendClient.send(new DetectSentimentCommand({
    Text: description,
    LanguageCode: 'en',
  }));
  confidenceScores.push(sentiment.SentimentScore[sentiment.Sentiment]);
  
  // Calculate average confidence
  const avgConfidence = confidenceScores.reduce((sum, score) => sum + score, 0) / confidenceScores.length;
  
  return avgConfidence;
}
```

### 19a. Amazon SageMaker ML Models

**Responsibilities:**
- Train custom ML models for duplicate detection
- Train custom ML models for priority prediction
- Train custom ML models for department routing optimization
- Deploy models as SageMaker endpoints
- Invoke deployed models for real-time inference
- Continuously retrain models with new data

**SageMaker Integration:**
```typescript
import { SageMakerRuntimeClient, InvokeEndpointCommand } from '@aws-sdk/client-sagemaker-runtime';

const sagemakerClient = new SageMakerRuntimeClient({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

// Duplicate Detection Model
async function invokeDuplicateDetectionModel(
  description: string,
  location: GeoCoordinates
): Promise<{ isDuplicate: boolean; similarIssueIds: string[]; confidence: number }> {
  const payload = JSON.stringify({
    description,
    latitude: location.latitude,
    longitude: location.longitude,
  });
  
  const response = await sagemakerClient.send(new InvokeEndpointCommand({
    EndpointName: process.env.SAGEMAKER_DUPLICATE_DETECTION_ENDPOINT,
    ContentType: 'application/json',
    Body: payload,
  }));
  
  const result = JSON.parse(new TextDecoder().decode(response.Body));
  return result;
}

// Priority Prediction Model
async function invokePriorityPredictionModel(
  description: string,
  category: IssueCategory,
  location: GeoCoordinates,
  imageFeatures?: any
): Promise<{ predictedPriority: number; confidence: number }> {
  const payload = JSON.stringify({
    description,
    category,
    latitude: location.latitude,
    longitude: location.longitude,
    imageFeatures,
  });
  
  const response = await sagemakerClient.send(new InvokeEndpointCommand({
    EndpointName: process.env.SAGEMAKER_PRIORITY_PREDICTION_ENDPOINT,
    ContentType: 'application/json',
    Body: payload,
  }));
  
  const result = JSON.parse(new TextDecoder().decode(response.Body));
  return result;
}

// Department Routing Model
async function invokeDepartmentRoutingModel(
  description: string,
  category: IssueCategory,
  location: GeoCoordinates
): Promise<{ predictedDepartment: Department; confidence: number }> {
  const payload = JSON.stringify({
    description,
    category,
    latitude: location.latitude,
    longitude: location.longitude,
  });
  
  const response = await sagemakerClient.send(new InvokeEndpointCommand({
    EndpointName: process.env.SAGEMAKER_DEPARTMENT_ROUTING_ENDPOINT,
    ContentType: 'application/json',
    Body: payload,
  }));
  
  const result = JSON.parse(new TextDecoder().decode(response.Body));
  return result;
}
```

**Model Training Pipeline:**
```typescript
// Periodic model retraining (run as scheduled job)
async function retrainModels(): Promise<void> {
  // 1. Extract training data from DynamoDB and RDS
  const trainingData = await extractTrainingData();
  
  // 2. Upload to S3
  await uploadTrainingDataToS3(trainingData);
  
  // 3. Trigger SageMaker training jobs
  await triggerSageMakerTrainingJob('duplicate-detection', trainingData.s3Path);
  await triggerSageMakerTrainingJob('priority-prediction', trainingData.s3Path);
  await triggerSageMakerTrainingJob('department-routing', trainingData.s3Path);
  
  // 4. Monitor training jobs
  // 5. Deploy new models to endpoints when training completes
  // 6. A/B test new models against existing models
  // 7. Promote new models if performance improves
}

async function extractTrainingData(): Promise<any> {
  // Extract historical issues with:
  // - Description, category, location
  // - Actual priority (based on resolution time and community engagement)
  // - Actual department (including manual overrides)
  // - Duplicate relationships
  
  const issues = await queryHistoricalIssues();
  
  return {
    duplicateDetection: prepareDuplicateDetectionData(issues),
    priorityPrediction: preparePriorityPredictionData(issues),
    departmentRouting: prepareDepartmentRoutingData(issues),
    s3Path: 's3://civic-issues-ml-training/data/',
  };
}
```

**Model Monitoring:**
```typescript
// Monitor model performance
async function monitorModelPerformance(): Promise<void> {
  // Track metrics:
  // - Duplicate detection accuracy (precision, recall, F1)
  // - Priority prediction MAE (mean absolute error)
  // - Department routing accuracy
  // - Model inference latency
  
  const metrics = await calculateModelMetrics();
  
  // Send to CloudWatch
  await publishMetricsToCloudWatch(metrics);
  
  // Alert if performance degrades
  if (metrics.duplicateDetectionF1 < 0.85) {
    await sendAlert('Duplicate detection model performance degraded');
  }
}
```

**Responsibilities:**
- Retrieve image from S3 URL
- Invoke AWS Rekognition for image classification
- Invoke AWS Comprehend for text analysis
- Map Rekognition labels to issue categories
- Extract urgency score from Comprehend sentiment and entities
- Update Issue_Report with AI results
- Trigger Priority Calculator

**Rekognition Integration:**
```typescript
interface RekognitionAnalysis {
  labels: Array<{ name: string; confidence: number }>;
  moderationLabels: Array<{ name: string; confidence: number }>;
}

function mapLabelsToCategory(labels: RekognitionLabel[]): {
  category: IssueCategory;
  confidence: number;
} {
  // Map Rekognition labels to issue categories
  // e.g., "Pothole", "Asphalt", "Road" → 'pothole'
  // "Trash", "Garbage", "Litter" → 'garbage'
  // "Street Light", "Lamp Post" → 'streetlight'
}
```

**Comprehend Integration:**
```typescript
interface ComprehendAnalysis {
  sentiment: 'POSITIVE' | 'NEGATIVE' | 'NEUTRAL' | 'MIXED';
  sentimentScore: {
    positive: number;
    negative: number;
    neutral: number;
    mixed: number;
  };
  entities: Array<{
    text: string;
    type: 'LOCATION' | 'ORGANIZATION' | 'DATE' | 'QUANTITY' | 'OTHER';
    score: number;
  }>;
  keyPhrases: Array<{ text: string; score: number }>;
}

function calculateUrgencyScore(analysis: ComprehendAnalysis, description: string): number {
  // Base urgency on sentiment (negative = more urgent)
  // Boost for safety keywords: "dangerous", "urgent", "emergency", "broken", "hazard"
  // Return score 1-5
}
```

**AWS SDK Configuration:**
```typescript
import { RekognitionClient, DetectLabelsCommand, DetectModerationLabelsCommand } from '@aws-sdk/client-rekognition';
import { ComprehendClient, DetectSentimentCommand, DetectEntitiesCommand, DetectKeyPhrasesCommand } from '@aws-sdk/client-comprehend';

// Configure with environment variables
const rekognitionClient = new RekognitionClient({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

const comprehendClient = new ComprehendClient({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});
```

### 20. Priority Calculator

**Responsibilities:**
- Calculate priority score based on multiple factors from ML pipeline
- Query nearby issues for density calculation (via Elasticsearch)
- Apply time-based decay for older issues
- Consider community impact from community analysis
- Update Issue_Report with priority score in DynamoDB and Redis cache
- Trigger Routing Engine

**Priority Algorithm:**
```typescript
interface PriorityFactors {
  urgencyScore: number;        // 1-5 from Priority Classification ML component
  densityMultiplier: number;   // 1.0-3.0 based on nearby issues from Community Analysis
  frequencyBoost: number;      // 1.0-2.0 for repeated reports
  communitySupport: number;    // 1.0-1.5 based on upvotes
  communityImpact: number;     // 0-100 from Community Analysis
  timeDecay: number;           // 0.5-1.0 based on age
  confidenceScore: number;     // 0-1 from Confidence Scoring
}

async function calculatePriority(issueId: string): Promise<number> {
  const issue = await getIssue(issueId);
  const mlResults = await getMLResults(issueId);
  
  const factors: PriorityFactors = {
    urgencyScore: mlResults.priorityClass.urgencyScore,
    densityMultiplier: calculateDensityMultiplier(mlResults.communityAnalysis.nearbyIssueCount),
    frequencyBoost: await calculateFrequencyBoost(issue.location),
    communitySupport: calculateCommunitySupport(issue.upvotes, issue.downvotes),
    communityImpact: mlResults.communityAnalysis.communityImpactScore,
    timeDecay: calculateTimeDecay(issue.createdAt),
    confidenceScore: mlResults.confidenceScore,
  };
  
  const basePriority = factors.urgencyScore * 20; // Scale to 0-100
  const adjusted = basePriority 
    * factors.densityMultiplier 
    * factors.frequencyBoost 
    * factors.communitySupport 
    * (1 + factors.communityImpact / 100) // Add community impact
    * factors.timeDecay
    * factors.confidenceScore; // Weight by confidence
    
  const finalPriority = Math.min(100, Math.max(0, adjusted));
  
  // Update in DynamoDB
  await updateIssuePriority(issueId, finalPriority);
  
  // Update in Redis cache
  await invalidateIssueCache(issueId);
  
  // Update in Elasticsearch
  await esClient.update({
    index: 'issues',
    id: issueId,
    body: {
      doc: { priorityScore: finalPriority },
    },
  });
  
  return finalPriority;
}

function calculateDensityMultiplier(nearbyCount: number): number {
  // More nearby issues = higher priority
  return Math.min(3.0, 1.0 + (nearbyCount * 0.2));
}

async function calculateFrequencyBoost(location: GeoCoordinates): Promise<number> {
  // Query Elasticsearch for issues at same location
  const sameLocationIssues = await esClient.search({
    index: 'issues',
    body: {
      query: {
        geo_distance: {
          distance: '50m', // Very close
          location: {
            lat: location.latitude,
            lon: location.longitude,
          },
        },
      },
    },
  });
  
  const count = sameLocationIssues.hits.total.value;
  return Math.min(2.0, 1.0 + (count * 0.1));
}

function calculateCommunitySupport(upvotes: number, downvotes: number): number {
  const netVotes = upvotes - downvotes;
  return Math.min(1.5, 1.0 + (netVotes * 0.05));
}

function calculateTimeDecay(createdAt: Date): number {
  const ageInDays = (Date.now() - new Date(createdAt).getTime()) / (1000 * 60 * 60 * 24);
  
  if (ageInDays < 7) return 1.0;
  if (ageInDays < 14) return 0.9;
  if (ageInDays < 30) return 0.8;
  return 0.5;
}
```

### 21. Department Mapping Logic (Routing Engine)

**Responsibilities:**
- Determine appropriate department based on issue category
- Use SageMaker model for intelligent routing
- Learn from historical manual overrides
- Update Issue_Report with assigned department
- Trigger state machine transition to "assigned"
- Send notification to department and citizen

**Routing Logic:**
```typescript
interface RoutingRule {
  category: IssueCategory;
  defaultDepartment: Department;
  confidence: number;
}

const DEFAULT_ROUTING: RoutingRule[] = [
  { category: 'pothole', defaultDepartment: 'roads', confidence: 0.95 },
  { category: 'garbage', defaultDepartment: 'sanitation', confidence: 0.95 },
  { category: 'streetlight', defaultDepartment: 'utilities', confidence: 0.95 },
  { category: 'graffiti', defaultDepartment: 'sanitation', confidence: 0.80 },
  { category: 'other', defaultDepartment: 'general', confidence: 0.50 },
];

async function routeIssue(issueId: string): Promise<Department> {
  const issue = await getIssue(issueId);
  
  // Use SageMaker model for intelligent routing
  const sagemakerPrediction = await invokeDepartmentRoutingModel(
    issue.description,
    issue.aiPredictedCategory,
    issue.location
  );
  
  // If SageMaker confidence is high, use its prediction
  let department: Department;
  if (sagemakerPrediction.confidence > 0.8) {
    department = sagemakerPrediction.predictedDepartment;
  } else {
    // Fall back to rule-based routing
    const rule = DEFAULT_ROUTING.find(r => r.category === issue.aiPredictedCategory);
    department = rule?.defaultDepartment || 'general';
  }
  
  // Update issue
  await updateIssueDepartment(issueId, department);
  
  // Transition state to "assigned"
  await transitionIssueState(issueId, 'assigned', 'system', 'Auto-assigned by routing engine');
  
  // Send notifications
  await sendDepartmentNotification(issueId, department);
  await sendCitizenNotification(issueId, 'assigned');
  
  return department;
}

// Collect feedback for model retraining
async function recordRoutingFeedback(issueId: string, manualDepartment: Department): Promise<void> {
  // When admin manually overrides department, record this as training data
  const issue = await getIssue(issueId);
  
  await storeFeedbackForRetraining({
    issueId,
    description: issue.description,
    category: issue.aiPredictedCategory,
    location: issue.location,
    predictedDepartment: issue.assignedDepartment,
    actualDepartment: manualDepartment,
    timestamp: new Date(),
  });
}
```

### 22. Status Update Handler

**Responsibilities:**
- Validate status transitions
- Update Issue_Report status in DynamoDB
- Record status change history
- Send notifications via SendGrid or Nodemailer
- Broadcast Socket.io message to connected clients
- Update Redis cache and Elasticsearch index

**Status Transition Rules:**
```typescript
const VALID_TRANSITIONS: Map<IssueStatus, IssueStatus[]> = new Map([
  ['submitted', ['assigned']],
  ['assigned', ['in_progress', 'submitted']], // Can revert if mis-assigned
  ['in_progress', ['resolved', 'assigned']],
  ['resolved', ['closed', 'in_progress']], // Can reopen
  ['closed', ['in_progress']], // Can reopen if needed
]);

function isValidTransition(from: IssueStatus, to: IssueStatus): boolean {
  return VALID_TRANSITIONS.get(from)?.includes(to) || false;
}
```

**SendGrid/Nodemailer Integration:**
```typescript
// Option 1: SendGrid
import sgMail from '@sendgrid/mail';

sgMail.setApiKey(process.env.SENDGRID_API_KEY);

async function sendStatusUpdateEmail(issue: IssueReport, citizenEmail: string): Promise<void> {
  const msg = {
    to: citizenEmail,
    from: process.env.SENDGRID_FROM_EMAIL,
    subject: `Issue #${issue.id} Status Update`,
    text: `Your reported issue has been updated to: ${issue.status}`,
    html: `<p>Your reported issue has been updated to: <strong>${issue.status}</strong></p>`,
  };
  await sgMail.send(msg);
}

// Option 2: Nodemailer (SMTP)
import nodemailer from 'nodemailer';

const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: parseInt(process.env.SMTP_PORT || '587'),
  secure: false,
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

async function sendStatusUpdateEmailSMTP(issue: IssueReport, citizenEmail: string): Promise<void> {
  await transporter.sendMail({
    from: process.env.EMAIL_FROM,
    to: citizenEmail,
    subject: `Issue #${issue.id} Status Update`,
    text: `Your reported issue has been updated to: ${issue.status}`,
    html: `<p>Your reported issue has been updated to: <strong>${issue.status}</strong></p>`,
  });
}
```

**Socket.io Broadcasting:**
```typescript
import { Server as SocketIOServer } from 'socket.io';

function broadcastStatusUpdate(io: SocketIOServer, issue: IssueReport): void {
  // Broadcast to all connected clients
  io.emit('issue:status-update', {
    issueId: issue.id,
    status: issue.status,
    updatedAt: issue.updatedAt,
  });
  
  // Broadcast to specific citizen's room
  io.to(`citizen:${issue.citizenId}`).emit('issue:update', issue);
}
```

### 23. Reputation System

**Responsibilities:**
- Track citizen reputation scores based on contributions and behavior
- Award badges for positive contributions
- Detect and moderate negative behavior
- Enforce warning and banned states
- Integrate with NLP for content moderation

**Reputation Scoring:**
```typescript
interface ReputationConfig {
  points: {
    issueUpvote: number;           // +5 points
    issueDownvote: number;          // -3 points
    commentUpvote: number;          // +2 points
    commentDownvote: number;        // -2 points
    issueResolved: number;          // +10 points
    inappropriateContent: number;   // -10 points
    hatefulLanguage: number;        // -20 points
  };
  thresholds: {
    warningState: number;           // -50 points
    bannedState: number;            // -100 points
  };
  badges: Array<{
    name: string;
    description: string;
    requiredPoints: number;
    icon: string;
  }>;
}

const DEFAULT_REPUTATION_CONFIG: ReputationConfig = {
  points: {
    issueUpvote: 5,
    issueDownvote: -3,
    commentUpvote: 2,
    commentDownvote: -2,
    issueResolved: 10,
    inappropriateContent: -10,
    hatefulLanguage: -20,
  },
  thresholds: {
    warningState: -50,
    bannedState: -100,
  },
  badges: [
    { name: 'Contributor', description: 'Submitted first issue', requiredPoints: 0, icon: '🌟' },
    { name: 'Helpful Citizen', description: 'Earned 50 reputation points', requiredPoints: 50, icon: '👍' },
    { name: 'Community Leader', description: 'Earned 200 reputation points', requiredPoints: 200, icon: '🏆' },
    { name: 'Trusted Reporter', description: 'Earned 500 reputation points', requiredPoints: 500, icon: '⭐' },
  ],
};
```

**Reputation Calculation:**
```typescript
interface ReputationEvent {
  citizenId: string;
  eventType: 'issue_upvote' | 'issue_downvote' | 'comment_upvote' | 'comment_downvote' | 
             'issue_resolved' | 'inappropriate_content' | 'hateful_language';
  points: number;
  timestamp: Date;
  relatedId: string; // Issue or comment ID
}

async function updateReputation(event: ReputationEvent): Promise<void> {
  // 1. Update citizen's reputation score
  const citizen = await getCitizen(event.citizenId);
  citizen.reputationScore += event.points;
  
  // 2. Check for badge awards
  const newBadges = checkBadgeEligibility(citizen.reputationScore, citizen.badges);
  citizen.badges.push(...newBadges);
  
  // 3. Check for state changes
  if (citizen.reputationScore <= DEFAULT_REPUTATION_CONFIG.thresholds.bannedState) {
    citizen.accountState = 'banned';
  } else if (citizen.reputationScore <= DEFAULT_REPUTATION_CONFIG.thresholds.warningState) {
    citizen.accountState = 'warning';
  } else if (citizen.accountState !== 'active') {
    // Restore to active if reputation improves
    citizen.accountState = 'active';
  }
  
  // 4. Save changes
  await saveCitizen(citizen);
  
  // 5. Log reputation event
  await logReputationEvent(event);
}

function checkBadgeEligibility(score: number, currentBadges: string[]): Array<Badge> {
  return DEFAULT_REPUTATION_CONFIG.badges
    .filter(badge => score >= badge.requiredPoints && !currentBadges.includes(badge.name))
    .map(badge => ({ name: badge.name, awardedAt: new Date() }));
}
```

**Content Moderation Integration:**
```typescript
async function moderateComment(comment: CommentDocument): Promise<void> {
  // Use AWS Comprehend for sentiment and toxicity detection
  const analysis = await analyzeCommentToxicity(comment.text);
  
  if (analysis.toxicity > 0.7) {
    // High toxicity detected
    await updateReputation({
      citizenId: comment.citizenId,
      eventType: 'hateful_language',
      points: DEFAULT_REPUTATION_CONFIG.points.hatefulLanguage,
      timestamp: new Date(),
      relatedId: comment.commentId,
    });
    
    // Flag comment for review
    comment.flagged = true;
    comment.moderationReason = 'Hateful language detected';
    await saveComment(comment);
  } else if (analysis.toxicity > 0.5) {
    // Moderate toxicity
    await updateReputation({
      citizenId: comment.citizenId,
      eventType: 'inappropriate_content',
      points: DEFAULT_REPUTATION_CONFIG.points.inappropriateContent,
      timestamp: new Date(),
      relatedId: comment.commentId,
    });
  }
}

async function analyzeCommentToxicity(text: string): Promise<{ toxicity: number }> {
  // Use AWS Comprehend sentiment analysis
  const sentiment = await comprehendClient.send(new DetectSentimentCommand({
    Text: text,
    LanguageCode: 'en',
  }));
  
  // Check for hate speech keywords
  const hateKeywords = ['hate', 'stupid', 'idiot', 'trash', 'garbage person'];
  const containsHate = hateKeywords.some(keyword => text.toLowerCase().includes(keyword));
  
  // Calculate toxicity score (0-1)
  const sentimentScore = sentiment.SentimentScore?.Negative || 0;
  const toxicity = containsHate ? Math.max(0.7, sentimentScore) : sentimentScore;
  
  return { toxicity };
}
```

**Feature Restrictions:**
```typescript
function canPerformAction(citizen: UserDocument, action: string): boolean {
  if (citizen.accountState === 'banned') {
    // Banned users cannot perform any actions
    return false;
  }
  
  if (citizen.accountState === 'warning') {
    // Warning state users have limited features
    const restrictedActions = ['submit_issue', 'post_comment', 'vote'];
    if (restrictedActions.includes(action)) {
      // Allow but with rate limiting
      return checkWarningStateRateLimit(citizen.userId, action);
    }
  }
  
  return true;
}

function checkWarningStateRateLimit(userId: string, action: string): boolean {
  // Warning state users have stricter rate limits
  const limits = {
    submit_issue: { count: 2, window: 24 * 60 * 60 * 1000 }, // 2 per day
    post_comment: { count: 5, window: 24 * 60 * 60 * 1000 }, // 5 per day
    vote: { count: 10, window: 24 * 60 * 60 * 1000 },        // 10 per day
  };
  
  // Check rate limit (implementation depends on caching strategy)
  return checkRateLimit(userId, action, limits[action]);
}
```

### 10. Analytics Engine

**Responsibilities:**
- Aggregate issue data for dashboard analytics
- Calculate top issue types
- Identify high-density zones using geospatial clustering
- Calculate average resolution times
- Generate trend data

**Analytics Queries:**
```typescript
interface AnalyticsQuery {
  dateRange: DateRange;
  department?: Department;
  category?: IssueCategory;
}

async function getTopIssueTypes(query: AnalyticsQuery): Promise<Array<{ category: IssueCategory; count: number }>> {
  // DynamoDB query with filtering
  // Scan with FilterExpression for date range and category
  // Aggregate results in application code
  // Alternative: Use DynamoDB Streams to maintain aggregated counts in separate table
}

async function getHighDensityZones(query: AnalyticsQuery): Promise<Array<DensityZone>> {
  // Query RDS PostgreSQL PostGIS for geospatial clustering
  // Use ST_ClusterDBSCAN or ST_ClusterKMeans
  // Return cluster centers with issue counts
}

async function getAvgResolutionTime(query: AnalyticsQuery): Promise<Map<IssueCategory, number>> {
  // Query resolved issues from DynamoDB
  // Filter by date range and category
  // Calculate time difference between createdAt and resolvedAt
  // Group by category, average in application code
}
```

## Data Models

### DynamoDB Schema

**Table: Issues**

```typescript
interface IssueDocument {
  // Partition Key
  issueId: string;                    // Primary key (UUID)
  
  // Attributes
  createdAt: string;                  // ISO 8601 timestamp
  citizenId: string;                  // GSI partition key
  photoUrl?: string;                  // S3 URL (optional)
  photoS3Key?: string;                // S3 object key for management (optional)
  audioUrl?: string;                  // S3 URL for audio file (optional)
  audioS3Key?: string;                // S3 object key for audio (optional)
  transcribedText?: string;           // Transcribed text from audio (optional)
  location: {
    latitude: number;
    longitude: number;
    accuracy: number;
  };
  description: string;
  language: string;                   // User's preferred language
  
  // AI Analysis Results
  aiPredictedCategory: IssueCategory;
  aiConfidence: number;
  manualCategory?: IssueCategory;
  urgencyScore: number;
  extractedEntities: Array<{ text: string; type: string }>;
  
  // ML Pipeline Results
  imageAnalysis?: {
    detectedIssueType: IssueCategory;
    confidence: number;
    qualityScore: number;
    detectedObjects: Array<{ name: string; confidence: number }>;
    visualFeatures: string[];
  };
  generatedDescription?: string;      // Enhanced description from ML
  communityAnalysis?: {
    nearbyIssueCount: number;
    categoryDistribution: Record<string, number>;
    avgPriority: number;
    communityImpactScore: number;
  };
  sentimentAnalysis?: {
    sentiment: string;
    sentimentScore: Record<string, number>;
  };
  confidenceScore?: number;           // Overall ML confidence (0-1)
  
  // Prioritization
  priorityScore: number;              // GSI sort key
  densityMultiplier: number;
  
  // Routing
  assignedDepartment: Department;     // GSI partition key
  
  // Status
  status: IssueStatus;                // GSI partition key
  statusHistory: Array<{
    status: IssueStatus;
    timestamp: string;
    updatedBy: string;
    reason?: string;
  }>;
  
  // SLA Tracking
  slaDeadline?: string;               // ISO 8601 timestamp
  slaStatus?: 'on_track' | 'at_risk' | 'breached' | 'completed';
  
  // Duplicate Detection
  isDuplicate: boolean;
  duplicateOfId?: string;
  similarityScore?: number;
  
  // Community Engagement
  upvotes: number;
  downvotes: number;
  commentCount: number;
  
  // Timestamps
  updatedAt: string;                  // ISO 8601 timestamp
  resolvedAt?: string;                // ISO 8601 timestamp
  
  // TTL (optional - for auto-archiving old resolved issues)
  ttl?: number;                       // Unix timestamp
}
```

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: issueId

// Global Secondary Index 1: CitizenIssuesIndex
// Partition Key: citizenId
// Sort Key: createdAt
// Projection: ALL

// Global Secondary Index 2: StatusPriorityIndex
// Partition Key: status
// Sort Key: priorityScore (descending)
// Projection: ALL

// Global Secondary Index 3: DepartmentStatusIndex
// Partition Key: assignedDepartment
// Sort Key: status
// Projection: ALL

// Global Secondary Index 4: CreatedAtIndex
// Partition Key: status (or a constant like "ISSUE")
// Sort Key: createdAt
// Projection: ALL
```

**Table: Comments**

```typescript
interface CommentDocument {
  // Partition Key
  commentId: string;                  // Primary key (UUID)
  
  // Attributes
  issueId: string;                    // GSI partition key
  citizenId: string;
  citizenName: string;
  text: string;
  createdAt: string;                  // ISO 8601 timestamp, GSI sort key
  flagged: boolean;
  moderationReason?: string;
}
```

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: commentId

// Global Secondary Index 1: IssueCommentsIndex
// Partition Key: issueId
// Sort Key: createdAt
// Projection: ALL
```

**Table: Votes**

```typescript
interface VoteDocument {
  // Composite Partition Key (issueId#citizenId)
  voteId: string;                     // Primary key: "issueId#citizenId"
  
  // Attributes
  issueId: string;                    // GSI partition key
  citizenId: string;
  voteType: 'upvote' | 'downvote';
  createdAt: string;                  // ISO 8601 timestamp
}
```

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: voteId (composite: issueId#citizenId)

// Global Secondary Index 1: IssueVotesIndex
// Partition Key: issueId
// Sort Key: createdAt
// Projection: ALL
```

**Table: Users**

```typescript
interface UserDocument {
  // Partition Key
  userId: string;                     // Primary key (Cognito sub)
  
  // Attributes
  email: string;                      // GSI partition key (unique, from Cognito)
  cognitoUsername: string;            // Cognito username
  role: 'citizen' | 'administrator';  // Synced from Cognito groups
  name: string;
  createdAt: string;                  // ISO 8601 timestamp
  lastLoginAt?: string;               // ISO 8601 timestamp
  
  // Reputation System
  reputationScore: number;            // Default: 0, GSI sort key
  accountState: 'active' | 'warning' | 'banned'; // Default: 'active'
  badges: Array<{
    name: string;
    awardedAt: string;                // ISO 8601 timestamp
  }>;
  reputationHistory: Array<{
    eventType: string;
    points: number;
    timestamp: string;                // ISO 8601 timestamp
    relatedId: string;
  }>;
}
```

**Note:** Authentication is handled by AWS Cognito. This table stores additional user metadata (reputation, badges, etc.) that is not managed by Cognito. User records are created via Cognito Lambda trigger (post-confirmation) when users sign up.

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: userId (Cognito sub)

// Global Secondary Index 1: EmailIndex
// Partition Key: email
// Projection: ALL

// Global Secondary Index 2: ReputationLeaderboardIndex
// Partition Key: accountState (or constant "USER")
// Sort Key: reputationScore (descending)
// Projection: ALL

// Global Secondary Index 3: AccountStateIndex
// Partition Key: accountState
// Sort Key: reputationScore
// Projection: ALL
```

**Table: ReputationEvents**

```typescript
interface ReputationEventDocument {
  // Partition Key
  eventId: string;                    // Primary key (UUID)
  
  // Attributes
  citizenId: string;                  // GSI partition key
  eventType: string;
  points: number;
  timestamp: string;                  // ISO 8601 timestamp, GSI sort key
  relatedId: string;                  // Issue or comment ID
  description: string;
}
```

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: eventId

// Global Secondary Index 1: CitizenEventsIndex
// Partition Key: citizenId
// Sort Key: timestamp (descending)
// Projection: ALL
```

**Table: AuditTrail**

```typescript
interface AuditTrailDocument {
  // Partition Key
  eventId: string;                    // Primary key (UUID)
  
  // Attributes
  issueId?: string;                   // GSI partition key (optional)
  userId?: string;                    // GSI partition key (optional)
  eventType: string;                  // status_change, department_change, bulk_update, etc.
  oldValue?: any;
  newValue?: any;
  performedBy: string;
  reason?: string;
  timestamp: string;                  // ISO 8601 timestamp, GSI sort key
  ipAddress?: string;
  userAgent?: string;
}
```

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: eventId

// Global Secondary Index 1: IssueAuditIndex
// Partition Key: issueId
// Sort Key: timestamp (descending)
// Projection: ALL

// Global Secondary Index 2: UserAuditIndex
// Partition Key: userId
// Sort Key: timestamp (descending)
// Projection: ALL

// Global Secondary Index 3: EventTypeIndex
// Partition Key: eventType
// Sort Key: timestamp (descending)
// Projection: ALL
```

**Table: Translations**

```typescript
interface TranslationDocument {
  // Partition Key
  language: string;                   // Primary key (e.g., 'en', 'es', 'fr')
  
  // Attributes
  translations: Record<string, string>; // Key-value pairs of translations
  version: string;                    // Version for cache invalidation
  updatedAt: string;                  // ISO 8601 timestamp
}
```

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: language
```

**Table: SLAConfig**

```typescript
interface SLAConfigDocument {
  // Partition Key
  category: IssueCategory;            // Primary key
  
  // Attributes
  deadlineHours: number;              // SLA deadline in hours
  warningThresholdPercent: number;    // Percentage of time remaining to trigger warning
  escalationRules: Array<{
    atHoursRemaining: number;
    notifyRoles: string[];
  }>;
  updatedAt: string;                  // ISO 8601 timestamp
}
```

**DynamoDB Indexes:**
```typescript
// Primary Key
// Partition Key: category
```

### RDS PostgreSQL Schema (with PostGIS)

**Table: issues_geospatial**

This table is synchronized from DynamoDB for efficient geospatial analytics and clustering.

```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE issues_geospatial (
  issue_id VARCHAR(255) PRIMARY KEY,
  location GEOGRAPHY(POINT, 4326),
  category VARCHAR(50),
  status VARCHAR(50),
  priority_score DECIMAL(5,2),
  created_at TIMESTAMP,
  resolved_at TIMESTAMP,
  department VARCHAR(50),
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_location ON issues_geospatial USING GIST(location);
CREATE INDEX idx_status ON issues_geospatial(status);
CREATE INDEX idx_created_at ON issues_geospatial(created_at);
CREATE INDEX idx_department ON issues_geospatial(department);
```

**Synchronization Strategy:**
- Use DynamoDB Streams to detect changes
- Lambda function or EC2 background process to sync to RDS
- Update PostgreSQL in near real-time
- Handle sync failures with retry queue
- Accept eventual consistency for analytics

### S3 Configuration

**Bucket Structure:**
```
civic-issues-images/
├── uploads/
│   ├── {year}/
│   │   ├── {month}/
│   │   │   ├── {issueId}.jpg
│   │   │   └── {issueId}-thumb.jpg
```

**S3 Bucket Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::civic-issues-images/uploads/*"
    }
  ]
}
```

**Pre-signed URL Generation:**
```typescript
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

const s3Client = new S3Client({
  region: process.env.AWS_REGION,
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
});

async function generatePresignedUploadUrl(issueId: string, contentType: string): Promise<string> {
  const key = `uploads/${new Date().getFullYear()}/${new Date().getMonth() + 1}/${issueId}.jpg`;
  
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET_NAME,
    Key: key,
    ContentType: contentType,
  });
  
  // URL expires in 15 minutes
  const presignedUrl = await getSignedUrl(s3Client, command, { expiresIn: 900 });
  
  return presignedUrl;
}

// Get public URL after upload
function getPublicUrl(key: string): string {
  return `https://${process.env.S3_BUCKET_NAME}.s3.${process.env.AWS_REGION}.amazonaws.com/${key}`;
}
```

**Image Management:**
```typescript
import { S3Client, DeleteObjectCommand, CopyObjectCommand } from '@aws-sdk/client-s3';

// Generate thumbnail (use Lambda with Sharp or EC2 processing)
async function generateThumbnail(sourceKey: string): Promise<string> {
  // Download from S3, resize with Sharp, upload thumbnail
  const thumbnailKey = sourceKey.replace('.jpg', '-thumb.jpg');
  // Implementation depends on processing location (Lambda or EC2)
  return thumbnailKey;
}

// Delete image when issue is deleted
async function deleteImage(key: string): Promise<void> {
  const command = new DeleteObjectCommand({
    Bucket: process.env.S3_BUCKET_NAME,
    Key: key,
  });
  await s3Client.send(command);
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Issue Submission Properties

**Property 1: Valid issue creation requires photo and location**
*For any* issue submission, if it contains both a photo and GPS coordinates, then the system should create an Issue_Report with a unique ID and "submitted" status; if either is missing, the submission should be rejected.
**Validates: Requirements 1.2, 1.3, 1.5**

**Property 2: Issue data round-trip consistency**
*For any* valid Issue_Report with description, photo, and location data, storing and then retrieving the report should return equivalent values for all fields.
**Validates: Requirements 1.4, 11.1**

**Property 3: GPS capture on photo submission**
*For any* photo capture action through the mobile interface, the system should automatically obtain and attach GPS coordinates to the submission.
**Validates: Requirements 1.1**

### AI Classification Properties

**Property 4: All photos receive classification**
*For any* Issue_Report containing a photo, the AI_Classifier should produce a predicted category from the valid set (pothole, garbage, streetlight, graffiti, other) with an associated confidence score.
**Validates: Requirements 2.1, 2.2, 2.3**

**Property 5: Low confidence triggers manual selection**
*For any* AI classification with confidence below the defined threshold, the system should prompt for manual category selection and store both the AI prediction and manual override.
**Validates: Requirements 2.4, 2.5**

### NLP Analysis Properties

**Property 6: Text descriptions receive urgency analysis**
*For any* Issue_Report containing a text description, the NLP_Analyzer should extract urgency indicators and assign an urgency score between 1 and 5 (inclusive).
**Validates: Requirements 3.1, 3.2**

**Property 7: Entity extraction completeness**
*For any* text description, the NLP_Analyzer should extract key entities and store them with the Issue_Report, making them retrievable in subsequent queries.
**Validates: Requirements 3.4, 3.5**

### Prioritization Properties

**Property 8: All reports receive priority scores**
*For any* created Issue_Report, the Priority_Engine should calculate and assign a priority score based on urgency, density, frequency, and time factors.
**Validates: Requirements 4.1**

**Property 9: Density increases priority**
*For any* two identical Issue_Reports at different locations, the report in the location with higher issue density (more reports within radius) should receive a higher priority score.
**Validates: Requirements 4.2**

**Property 10: Frequency increases priority**
*For any* location, if multiple issues are reported at the same coordinates, each subsequent report should receive a higher priority score than if it were the first report.
**Validates: Requirements 4.3**

**Property 11: Urgency affects priority**
*For any* two otherwise identical Issue_Reports with different urgency scores, the report with the higher urgency score should receive a higher priority score.
**Validates: Requirements 4.4**

**Property 12: Time decay reduces priority**
*For any* unresolved Issue_Report that hasn't been re-reported, its priority score should decrease over time, with older issues having lower priority than identical newer issues.
**Validates: Requirements 4.5**

**Property 13: Priority updates are persisted**
*For any* Issue_Report, when the priority score is recalculated (e.g., due to upvotes or time decay), the updated score should be stored and retrievable in subsequent queries.
**Validates: Requirements 4.6, 7.6**

### Routing Properties

**Property 14: All classified reports receive department assignment**
*For any* Issue_Report with an AI-predicted category, the Routing_Engine should assign a department and update the status to "assigned".
**Validates: Requirements 5.1, 5.4**

**Property 15: Category determines department routing**
*For any* two Issue_Reports with the same AI-predicted category, they should be routed to the same department (unless manually overridden).
**Validates: Requirements 5.2**

**Property 16: Department assignment triggers notification**
*For any* Issue_Report that receives a department assignment, the system should send a notification to the assigned department.
**Validates: Requirements 5.5**

### Status Tracking Properties

**Property 17: Status retrieval consistency**
*For any* citizen's submitted Issue_Reports, querying their issues should return all reports with their current status values.
**Validates: Requirements 6.1**

**Property 18: Valid status transitions only**
*For any* Issue_Report, status changes should only be allowed if they follow valid transition paths: submitted→assigned, assigned→in_progress, in_progress→resolved, resolved→closed, with allowed reversions.
**Validates: Requirements 6.2**

**Property 19: Status changes are timestamped and logged**
*For any* status change on an Issue_Report, the system should record the timestamp and add an entry to the status history, making the complete history retrievable.
**Validates: Requirements 6.3, 6.5**

**Property 20: Status changes trigger notifications**
*For any* Issue_Report status change, the system should send a notification to the reporting citizen.
**Validates: Requirements 6.4**

### Community Engagement Properties

**Property 21: Reports have associated threads**
*For any* created Issue_Report, the system should create an associated Community_Thread that allows comments.
**Validates: Requirements 7.1**

**Property 22: Comments are stored and retrievable**
*For any* comment posted to a Community_Thread, the comment should be stored and retrievable when querying the thread.
**Validates: Requirements 7.2**

**Property 23: Voting affects vote counts**
*For any* Issue_Report, when a citizen casts an upvote or downvote, the corresponding vote count should increase by one and be reflected in subsequent queries.
**Validates: Requirements 7.3, 7.4**

**Property 24: Content flagging is persisted**
*For any* Community_Thread content that is reported as inappropriate, the system should mark it as flagged and this flag should be retrievable.
**Validates: Requirements 7.5**

### Admin Dashboard Properties

**Property 25: All reports appear on map**
*For any* set of Issue_Reports, the map visualization should display all reports at their GPS coordinates.
**Validates: Requirements 8.1**

**Property 26: Color coding by category**
*For any* two Issue_Reports with the same category, they should be rendered with the same color on the map.
**Validates: Requirements 8.2**

**Property 27: AI metadata is displayed**
*For any* Issue_Report, the dashboard should display the AI-predicted category, confidence score, and urgency score.
**Validates: Requirements 8.3, 8.4**

**Property 28: Department override persistence**
*For any* Issue_Report, when an administrator manually overrides the assigned department, the new department should be stored and retrievable in subsequent queries.
**Validates: Requirements 8.5**

**Property 29: Admin status updates are persisted**
*For any* Issue_Report, when an administrator updates the status, the new status should be stored and reflected in all views.
**Validates: Requirements 8.6**

**Property 30: Department filtering correctness**
*For any* department filter applied by an administrator, all returned Issue_Reports should have that department assignment, and no reports with other departments should be included.
**Validates: Requirements 8.7**

### Analytics Properties

**Property 31: Top issue types calculation**
*For any* set of Issue_Reports within a date range, the analytics should correctly identify and rank the most frequently reported categories by count.
**Validates: Requirements 9.1**

**Property 32: High-density zone identification**
*For any* set of Issue_Reports, the system should identify geographic clusters where issue density exceeds normal levels and visualize them on a heat map.
**Validates: Requirements 9.2**

**Property 33: Resolution time calculation accuracy**
*For any* set of resolved Issue_Reports, the average resolution time (time from creation to resolution) should be correctly calculated per category and per department.
**Validates: Requirements 9.3, 9.4**

**Property 34: Date range filtering**
*For any* analytics query with a date range filter, all returned data should only include Issue_Reports created within that range.
**Validates: Requirements 9.5**

**Property 35: Trend data accuracy**
*For any* time period, the trend data should accurately reflect the count of issues created in each time bucket (day, week, or month).
**Validates: Requirements 9.6**

### Storage Properties

**Property 36: Photo storage round-trip**
*For any* uploaded photo, storing it in S3 and then retrieving it via the stored URL should return the same image data.
**Validates: Requirements 10.3**

**Property 37: Query filtering correctness**
*For any* query with filters (status, department, category, date range), all returned Issue_Reports should match all specified filter criteria.
**Validates: Requirements 11.2**

**Property 38: Geospatial query accuracy**
*For any* geospatial query with a center point and radius, all returned Issue_Reports should be within the specified distance, and no reports outside the radius should be included.
**Validates: Requirements 11.3**

**Property 39: Referential integrity maintenance**
*For any* Issue_Report with associated comments and votes, deleting or modifying the report should maintain referential integrity (either cascade or prevent deletion).
**Validates: Requirements 11.4**

**Property 40: Status history immutability**
*For any* Issue_Report with status changes, the historical status entries should never be deleted or modified, only appended to.
**Validates: Requirements 11.5**

### Authorization Properties

**Property 41: Authentication required for all actions**
*For any* API request to submit, view, or modify Issue_Reports, the system should reject requests without valid authentication credentials.
**Validates: Requirements 12.1**

**Property 42: Role-based access control**
*For any* authenticated user, if they have the Citizen role, they should be able to access citizen features but not admin features; if they have the Administrator role, they should access both citizen and admin features.
**Validates: Requirements 12.2, 12.3, 12.4**

**Property 43: Citizens cannot modify status or department**
*For any* authenticated citizen user, attempts to modify Issue_Report status or department assignments should be rejected with an authorization error.
**Validates: Requirements 12.5**

### Reputation System Properties

**Property 44: Upvotes increase reputation**
*For any* citizen who receives an upvote on their Issue_Report, their Reputation_Score should increase by the configured points value.
**Validates: Requirements 13.1**

**Property 45: Downvotes decrease reputation**
*For any* citizen who receives a downvote on their Issue_Report or comment, their Reputation_Score should decrease by the configured points value.
**Validates: Requirements 13.4**

**Property 46: Badge awards at thresholds**
*For any* citizen whose Reputation_Score reaches a badge threshold, the system should award the corresponding badge and it should appear in their profile.
**Validates: Requirements 13.3**

**Property 47: Hateful language reduces reputation**
*For any* comment containing hateful or inappropriate language detected by the NLP_Analyzer, the author's Reputation_Score should decrease by the configured penalty.
**Validates: Requirements 13.5**

**Property 48: Warning state triggers at threshold**
*For any* citizen whose Reputation_Score falls below the warning threshold, their account state should change to Warning_State.
**Validates: Requirements 13.6**

**Property 49: Warning state restricts features**
*For any* citizen in Warning_State, attempts to perform restricted actions should be subject to stricter rate limits.
**Validates: Requirements 13.7**

**Property 50: Banned state prevents all interactions**
*For any* citizen in Banned_State, attempts to comment, vote, or submit Issue_Reports should be rejected.
**Validates: Requirements 13.9**

**Property 51: Reputation score is displayed**
*For any* citizen's profile or contribution, their current Reputation_Score and earned badges should be visible to other users.
**Validates: Requirements 13.10**

**Property 52: Reputation events are logged**
*For any* reputation change, the system should create a reputation event record with the event type, points, and timestamp, making it retrievable in the citizen's reputation history.
**Validates: Requirements 13.1, 13.2, 13.4, 13.5**

## Error Handling

### Client-Side Errors

**Photo Capture Failures:**
- If camera access is denied, display clear error message with instructions to enable permissions
- If GPS is unavailable, prompt user to enable location services or manually enter address
- If photo upload to S3 fails, retry with exponential backoff (3 attempts), then allow offline queuing

**Network Failures:**
- Implement offline-first approach: queue submissions locally when network unavailable
- Display clear network status indicator
- Sync queued submissions when connection restored
- Show submission status (pending, syncing, completed)

**Validation Errors:**
- Display inline validation errors for missing required fields
- Prevent submission until all required fields are valid
- Provide helpful error messages (e.g., "Photo and location are required")

### Server-Side Errors

**AI Service Failures:**
- If Rekognition fails: log error, fall back to manual category selection, flag for retry
- If Comprehend fails: log error, use default urgency score (3), flag for retry
- Implement circuit breaker pattern to prevent cascading failures
- Return partial results when possible (e.g., classification without NLP)
- Cache AWS credentials and refresh before expiration

**Database Errors:**
- Implement retry logic with exponential backoff for transient failures
- Use DynamoDB conditional writes to prevent duplicate submissions
- Log all database errors for monitoring
- Return 503 Service Unavailable for persistent database issues
- Implement connection pooling for RDS PostgreSQL
- Handle DynamoDB throttling with exponential backoff and jitter

**Storage Errors:**
- If S3 upload fails: retry with exponential backoff, return error after 3 attempts
- Validate file size and type before upload (max 10MB, JPEG/PNG only)
- Clean up orphaned S3 objects (photos without corresponding Issue_Reports)
- Handle S3 rate limits gracefully with exponential backoff

**Rate Limiting:**
- Implement per-user rate limits: 10 submissions per hour, 100 votes per hour
- Return 429 Too Many Requests with Retry-After header
- Use DynamoDB or ElastiCache (Redis) for rate limit tracking
- Store rate limit violations in DynamoDB for analysis

**Authorization Errors:**
- Return 401 Unauthorized for missing/invalid JWT tokens
- Return 403 Forbidden for insufficient permissions
- Log authorization failures for security monitoring
- Never expose internal error details to clients
- Implement JWT token refresh mechanism

### Data Consistency

**Eventual Consistency:**
- DynamoDB to RDS PostgreSQL sync may have slight delay (typically <5 seconds)
- Display loading states during data synchronization
- Implement optimistic UI updates with rollback on failure

**Geospatial Sync:**
- Sync DynamoDB to RDS PostgreSQL asynchronously using DynamoDB Streams
- Lambda function or EC2 background process handles sync
- Handle sync failures with retry queue and manual reconciliation
- Accept eventual consistency for analytics (not real-time critical)
- Monitor sync lag and alert if exceeds threshold

## Testing Strategy

### Unit Testing

**Focus Areas:**
- Input validation functions (photo/location requirements, text sanitization)
- Priority calculation algorithm with various input combinations
- Routing logic with different category mappings
- Status transition validation
- Authorization checks for different user roles
- Analytics calculation functions (averages, aggregations)
- JWT token generation and validation
- Password hashing and comparison
- Reputation score calculation with various events
- Badge eligibility checking
- Account state transitions (active → warning → banned)
- Content toxicity detection
- Feature restriction enforcement for warning/banned states

**Specific Examples:**
- Test priority calculation with edge cases: zero density, maximum density, extreme time decay
- Test status transitions: valid paths, invalid paths, edge cases (closed→in_progress)
- Test geospatial distance calculations with known coordinates
- Test vote counting with concurrent votes
- Test date range filtering with boundary dates
- Test JWT expiration and refresh logic
- Test bcrypt password hashing
- Test reputation score updates with multiple events
- Test badge awards at exact threshold values
- Test account state transitions at threshold boundaries
- Test content moderation with various toxicity levels
- Test feature restrictions for warning and banned users

**Integration Points:**
- Mock AWS service responses (Rekognition, Comprehend, S3, DynamoDB)
- Test Express route handlers with sample requests
- Test Socket.io connection handling and message broadcasting
- Test DynamoDB queries with local DynamoDB or test tables
- Test S3 upload with test bucket or LocalStack
- Test SendGrid/Nodemailer email sending with test mode

### Property-Based Testing

**Library:** Use `fast-check` for TypeScript/Node.js

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: civic-issue-reporting, Property {number}: {property_text}**

**Generator Strategies:**

```typescript
// Example generators for property tests
import fc from 'fast-check';

const arbGeoCoordinates = fc.record({
  latitude: fc.double({ min: -90, max: 90 }),
  longitude: fc.double({ min: -180, max: 180 }),
  accuracy: fc.double({ min: 0, max: 100 })
});

const arbIssueCategory = fc.constantFrom('pothole', 'garbage', 'streetlight', 'graffiti', 'other');

const arbIssueStatus = fc.constantFrom('submitted', 'assigned', 'in_progress', 'resolved', 'closed');

const arbDepartment = fc.constantFrom('roads', 'sanitation', 'utilities', 'parks', 'general');

const arbIssueReport = fc.record({
  issueId: fc.uuid(),
  citizenId: fc.uuid(),
  photoUrl: fc.webUrl(),
  location: arbGeoCoordinates,
  description: fc.string({ minLength: 10, maxLength: 500 }),
  aiPredictedCategory: arbIssueCategory,
  aiConfidence: fc.double({ min: 0, max: 1 }),
  urgencyScore: fc.integer({ min: 1, max: 5 }),
  priorityScore: fc.double({ min: 0, max: 100 }),
  assignedDepartment: arbDepartment,
  status: arbIssueStatus,
  createdAt: fc.date(),
  updatedAt: fc.date(),
  upvotes: fc.nat(),
  downvotes: fc.nat()
});
```

**Key Properties to Test:**
- Property 1: Valid issue creation (test with valid and invalid inputs)
- Property 2: Round-trip consistency (generate reports, store in DynamoDB, retrieve, compare)
- Property 9: Density increases priority (generate reports with varying densities)
- Property 11: Urgency affects priority (generate reports with different urgency scores)
- Property 18: Valid status transitions (generate random transition attempts)
- Property 23: Voting affects counts (generate random vote sequences)
- Property 30: Department filtering (generate reports, filter, verify all match)
- Property 37: Query filtering correctness (generate reports with various attributes, filter, verify)
- Property 38: Geospatial query accuracy (generate reports at known distances, query, verify)
- Property 44: Upvotes increase reputation (generate upvote events, verify score increases)
- Property 45: Downvotes decrease reputation (generate downvote events, verify score decreases)
- Property 48: Warning state at threshold (generate reputation events until threshold, verify state change)
- Property 50: Banned state prevents interactions (generate banned user, attempt actions, verify rejection)

**Edge Cases to Cover:**
- Empty/null descriptions
- GPS coordinates at boundaries (poles, date line)
- Extremely high vote counts
- Very old issues (time decay edge cases)
- Concurrent status updates
- Maximum file sizes
- Special characters in descriptions
- Multiple reports at exact same coordinates
- Invalid JWT tokens
- Expired JWT tokens
- Malformed DynamoDB keys
- Reputation score at exact threshold boundaries
- Multiple simultaneous reputation events for same user
- Badge awards when score crosses multiple thresholds at once
- Banned user attempting to restore account through positive actions
- Content with borderline toxicity scores

### End-to-End Testing

**Citizen Flow:**
1. Register and login (JWT token received)
2. Submit issue with photo upload to S3 via pre-signed URL and location
3. Verify issue appears in user's issue list with "submitted" status
4. Wait for AI processing (mock or use test images)
5. Verify issue shows predicted category and urgency
6. Verify issue status changes to "assigned"
7. Verify email notification received (SendGrid/Nodemailer test mode)
8. Add comment to issue thread
9. Upvote another issue
10. Verify priority recalculation
11. Receive Socket.io real-time update
12. Verify reputation score increased from upvote
13. Check for badge awards
14. View reputation history

**Admin Flow:**
1. Login as administrator (JWT with admin role)
2. View dashboard map with all issues
3. Filter by department
4. Verify only matching issues shown
5. Manually override department assignment
6. Update issue status to "in_progress"
7. Verify citizen receives email notification
8. Verify Socket.io broadcast sent
9. View analytics dashboard
10. Verify metrics match expected values
11. View reputation leaderboard
12. Review users in warning/banned states

**Reputation Flow:**
1. Citizen submits issue and receives upvotes
2. Verify reputation score increases
3. Verify badge awarded at threshold
4. Citizen posts inappropriate comment
5. Verify reputation score decreases
6. Continue negative behavior until warning threshold
7. Verify account state changes to warning
8. Verify feature restrictions applied
9. Attempt to submit issue (should be rate limited)
10. Continue negative behavior until banned threshold
11. Verify account state changes to banned
12. Attempt to comment/vote/submit (should be rejected)

**Performance Testing:**
- Load test: 100 concurrent issue submissions
- Stress test: 1000 issues in DynamoDB, query performance
- Geospatial query performance with varying radii
- Analytics calculation time with large datasets
- Socket.io connection scalability (100+ concurrent connections)
- JWT validation performance under load
- DynamoDB read/write capacity monitoring

### AWS Service Testing

**Rekognition:**
- Test with sample images of potholes, garbage, streetlights
- Verify label mapping to categories
- Test with ambiguous images (low confidence scenarios)
- Test with invalid image formats
- Test error handling when service is unavailable
- Mock responses for unit tests

**Comprehend:**
- Test with descriptions containing safety keywords
- Test with neutral descriptions
- Test with very short/long descriptions
- Verify entity extraction accuracy
- Test error handling when service is unavailable
- Mock responses for unit tests

### Database Testing

**DynamoDB:**
- Test GSI queries for common access patterns
- Test conditional writes for preventing duplicates
- Test pagination with LastEvaluatedKey
- Test DynamoDB Streams for change detection
- Test query performance with various partition key distributions
- Test TTL for auto-archiving old issues

**PostgreSQL with PostGIS:**
- Test ST_ClusterDBSCAN for density zones
- Test geospatial distance calculations
- Test sync from DynamoDB via Streams
- Test query performance with spatial indexes
- Test concurrent writes and transactions

### Third-Party Service Testing

**S3:**
- Test upload with various file sizes
- Test pre-signed URL generation and expiration
- Test retrieval of stored images
- Test cleanup of orphaned objects
- Test rate limit handling
- Use test bucket or LocalStack for CI/CD

**SendGrid/Nodemailer:**
- Test email sending with test mode
- Test email template rendering
- Test error handling for invalid emails
- Test rate limit handling
- Verify email delivery in staging environment

### Monitoring and Observability

**Application Metrics:**
- Issue submission rate
- AI classification success/failure rate
- Average priority calculation time
- Status update frequency
- API error rates by endpoint
- Response time percentiles (p50, p95, p99)
- Socket.io connection count
- JWT validation success/failure rate

**Logging:**
- Structured logging with correlation IDs (use Winston or Pino)
- Log all AI service calls with results
- Log all authorization failures
- Log all database errors
- Log all third-party service errors
- Use log levels appropriately (error, warn, info, debug)
- Send logs to CloudWatch Logs for centralized monitoring

**Monitoring Tools:**
- Use CloudWatch for EC2 instance monitoring and alarms
- Use CloudWatch Logs for application logs
- Use CloudWatch Metrics for custom application metrics
- Use X-Ray for distributed tracing (optional)
- Use Prometheus + Grafana for additional metrics (optional)
- Use Sentry or similar for error tracking
- Use RDS Performance Insights for database monitoring
- Use DynamoDB CloudWatch metrics for table monitoring
- Use S3 metrics for storage monitoring

**Alarms and Alerts:**
- High error rate (>5% of requests)
- AI service failures (>10% failure rate)
- Database connection failures
- S3 upload failures (>5%)
- SendGrid/Nodemailer delivery failures (>5%)
- High response time (p95 > 2 seconds)
- Socket.io connection drops
- DynamoDB throttling events
- RDS CPU/memory utilization (>80%)
- EC2 instance health check failures
- DynamoDB to RDS sync lag (>30 seconds)

**Health Check Endpoints:**
```typescript
// Express health check routes
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date() });
});

app.get('/health/detailed', async (req, res) => {
  const health = {
    status: 'ok',
    timestamp: new Date(),
    services: {
      dynamodb: await checkDynamoDBConnection(),
      rds: await checkRDSConnection(),
      rekognition: await checkAWSRekognition(),
      comprehend: await checkAWSComprehend(),
      s3: await checkS3Access(),
      email: await checkEmailService(),
    },
  };
  
  const allHealthy = Object.values(health.services).every(s => s.status === 'ok');
  res.status(allHealthy ? 200 : 503).json(health);
});
```

## Deployment Architecture

### AWS Infrastructure

**EC2 Configuration:**
- Instance Type: t3.medium or t3.large (2-4 vCPUs, 4-8 GB RAM)
- Auto Scaling Group with min 2, max 4 instances
- Application Load Balancer for traffic distribution
- Security Groups: Allow HTTP/HTTPS from ALB, SSH from bastion only
- IAM Role with permissions for S3, DynamoDB, RDS, Rekognition, Comprehend

**Application Load Balancer:**
- Target Group: EC2 instances on port 3000
- Health Check: /health endpoint
- SSL/TLS certificate from ACM
- Sticky sessions for Socket.io connections

**Auto Scaling Policy:**
- Scale up: CPU > 70% for 5 minutes
- Scale down: CPU < 30% for 10 minutes
- Target tracking: Maintain 60% CPU utilization

**VPC Configuration:**
```
VPC: 10.0.0.0/16
├── Public Subnets (2 AZs)
│   ├── 10.0.1.0/24 (us-east-1a)
│   └── 10.0.2.0/24 (us-east-1b)
│   └── Resources: ALB, NAT Gateways
├── Private Subnets (2 AZs)
│   ├── 10.0.10.0/24 (us-east-1a)
│   └── 10.0.11.0/24 (us-east-1b)
│   └── Resources: EC2 instances, RDS
```

**Security Groups:**
```typescript
// ALB Security Group
Inbound:
  - Port 80 (HTTP) from 0.0.0.0/0
  - Port 443 (HTTPS) from 0.0.0.0/0

// EC2 Security Group
Inbound:
  - Port 3000 from ALB Security Group
  - Port 22 from Bastion Security Group

// RDS Security Group
Inbound:
  - Port 5432 from EC2 Security Group
```

### DynamoDB Configuration

**Tables:**
- Issues: On-demand billing or provisioned (10 RCU, 10 WCU)
- Comments: On-demand billing
- Votes: On-demand billing
- Users: On-demand billing (stores additional user metadata, Cognito handles authentication)
- ReputationEvents: On-demand billing

**DynamoDB Streams:**
- Enable streams on Issues table
- Lambda function or EC2 process consumes stream
- Syncs data to RDS PostgreSQL for geospatial analytics

**Backup:**
- Point-in-time recovery enabled
- Daily backups retained for 7 days

### Amazon Cognito Configuration

**User Pool:**
- Name: civic-issues-users
- Sign-in options: Email
- Password policy:
  - Minimum length: 8 characters
  - Require uppercase, lowercase, numbers, special characters
- MFA: Optional (SMS or TOTP)
- Account recovery: Email verification
- Email verification required

**User Pool Groups:**
- **citizens**: Default group for all registered users
- **administrators**: Group for admin users with elevated permissions

**App Client:**
- Name: civic-issues-web-client
- Auth flows: USER_PASSWORD_AUTH, REFRESH_TOKEN_AUTH
- Token expiration:
  - Access token: 1 hour
  - ID token: 1 hour
  - Refresh token: 30 days

**Hosted UI (Optional):**
- Custom domain: auth.civicissues.com
- Social identity providers: Google, Facebook (optional)
- Custom branding with logo and colors

**Lambda Triggers:**
- Pre-signup: Validate email domain if needed
- Post-confirmation: Create user record in DynamoDB with default reputation
- Pre-token-generation: Add custom claims (reputation score, badges)

**Configuration:**
```typescript
import { CognitoIdentityProviderClient, AdminCreateUserCommand, AdminAddUserToGroupCommand } from '@aws-sdk/client-cognito-identity-provider';

const cognitoClient = new CognitoIdentityProviderClient({
  region: process.env.AWS_REGION,
});

// Create admin user
async function createAdminUser(email: string, temporaryPassword: string): Promise<void> {
  await cognitoClient.send(new AdminCreateUserCommand({
    UserPoolId: process.env.COGNITO_USER_POOL_ID,
    Username: email,
    UserAttributes: [
      { Name: 'email', Value: email },
      { Name: 'email_verified', Value: 'true' },
    ],
    TemporaryPassword: temporaryPassword,
  }));
  
  // Add to administrators group
  await cognitoClient.send(new AdminAddUserToGroupCommand({
    UserPoolId: process.env.COGNITO_USER_POOL_ID,
    Username: email,
    GroupName: 'administrators',
  }));
}
```

### RDS PostgreSQL Configuration

**Instance:**
- Instance Class: db.t3.medium (2 vCPUs, 4 GB RAM)
- Multi-AZ deployment for high availability
- Storage: 100 GB GP3 with auto-scaling
- PostgreSQL 16 with PostGIS extension

**Backup:**
- Automated backups: 7-day retention
- Backup window: 03:00-04:00 UTC
- Maintenance window: Sunday 04:00-05:00 UTC

**Read Replica (Optional):**
- For analytics queries to reduce load on primary

### S3 Configuration

**Bucket:**
- Name: civic-issues-images-{environment}
- Region: Same as EC2 instances
- Versioning: Enabled
- Lifecycle policy: Archive to Glacier after 1 year

**CORS Configuration:**
```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["PUT", "POST", "GET"],
    "AllowedOrigins": ["https://yourdomain.com"],
    "ExposeHeaders": ["ETag"]
  }
]
```

**Lifecycle Policy:**
```json
{
  "Rules": [
    {
      "Id": "ArchiveOldImages",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 365,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

### Amazon SQS Configuration

**Queue:**
- Name: civic-issues-ml-processing-queue
- Type: Standard Queue (for high throughput)
- Message Retention: 4 days
- Visibility Timeout: 5 minutes (time to process ML pipeline)
- Dead Letter Queue: civic-issues-ml-processing-dlq
- Max Receive Count: 3 (retry 3 times before moving to DLQ)

**Dead Letter Queue:**
- Name: civic-issues-ml-processing-dlq
- Message Retention: 14 days
- Used for failed messages that need manual investigation

**Configuration:**
```typescript
// SQS Queue URL
const QUEUE_URL = process.env.SQS_QUEUE_URL;

// Queue attributes
{
  "MessageRetentionPeriod": "345600", // 4 days
  "VisibilityTimeout": "300",         // 5 minutes
  "ReceiveMessageWaitTimeSeconds": "20", // Long polling
  "RedrivePolicy": {
    "deadLetterTargetArn": "arn:aws:sqs:region:account:civic-issues-ml-processing-dlq",
    "maxReceiveCount": "3"
  }
}
```

### Amazon ElastiCache (Redis) Configuration

**Cluster:**
- Engine: Redis 7.0
- Node Type: cache.t3.medium (2 vCPUs, 3.09 GB RAM)
- Number of Nodes: 2 (primary + replica for high availability)
- Multi-AZ: Enabled
- Automatic Failover: Enabled
- Encryption at rest: Enabled
- Encryption in transit: Enabled

**Use Cases:**
- Active complaints cache (TTL: 1 hour)
- Hot dashboard queries (TTL: 5 minutes)
- Translations cache (TTL: 24 hours)
- Rate limiting counters
- Socket.io adapter for multi-instance support

**Configuration:**
```typescript
// Redis connection
const redisClient = createClient({
  url: process.env.REDIS_URL,
  password: process.env.REDIS_PASSWORD,
  socket: {
    tls: true, // Enable TLS for encryption in transit
  },
});

// Cache key patterns
const CACHE_KEYS = {
  issue: (id: string) => `issue:${id}`,
  dashboard: (query: string) => `dashboard:${query}`,
  translations: (lang: string) => `translations:${lang}`,
  rateLimit: (userId: string, action: string) => `ratelimit:${userId}:${action}`,
};
```

### Amazon Elasticsearch Service Configuration

**Domain:**
- Version: Elasticsearch 7.10 or OpenSearch 2.x
- Instance Type: t3.medium.elasticsearch (2 vCPUs, 4 GB RAM)
- Number of Instances: 2 (for high availability)
- Dedicated Master: No (for cost optimization, enable for production)
- EBS Storage: 100 GB GP3 per instance
- Encryption at rest: Enabled
- Node-to-node encryption: Enabled
- Fine-grained access control: Enabled

**Indices:**
- issues: Main index for issue documents
- audit-trail: Index for audit events
- analytics: Aggregated analytics data

**Index Mappings:**
```json
{
  "issues": {
    "mappings": {
      "properties": {
        "issueId": { "type": "keyword" },
        "description": { 
          "type": "text",
          "fields": {
            "suggest": {
              "type": "completion"
            }
          }
        },
        "transcribedText": { "type": "text" },
        "category": { "type": "keyword" },
        "status": { "type": "keyword" },
        "location": { "type": "geo_point" },
        "createdAt": { "type": "date" },
        "priorityScore": { "type": "float" },
        "department": { "type": "keyword" }
      }
    }
  }
}
```

**Configuration:**
```typescript
// Elasticsearch client
const esClient = new Client({
  node: process.env.ELASTICSEARCH_URL,
  auth: {
    username: process.env.ELASTICSEARCH_USER,
    password: process.env.ELASTICSEARCH_PASSWORD,
  },
  ssl: {
    rejectUnauthorized: true,
  },
});
```

### Amazon CloudFront Configuration

**Distribution:**
- Origin: Application Load Balancer
- Price Class: Use All Edge Locations (or optimize for cost)
- SSL Certificate: ACM certificate for custom domain
- HTTP to HTTPS redirect: Enabled
- Compression: Enabled (gzip, brotli)

**Cache Behaviors:**
- Static assets (images, CSS, JS): Cache for 1 year
- API responses: No cache or short TTL (5 minutes)
- S3 images: Cache for 1 month

**Configuration:**
```typescript
// CloudFront distribution settings
{
  "Origins": [
    {
      "Id": "ALB",
      "DomainName": "civic-issues-alb-xxx.us-east-1.elb.amazonaws.com",
      "CustomOriginConfig": {
        "HTTPPort": 80,
        "HTTPSPort": 443,
        "OriginProtocolPolicy": "https-only"
      }
    },
    {
      "Id": "S3-Images",
      "DomainName": "civic-issues-images.s3.amazonaws.com",
      "S3OriginConfig": {
        "OriginAccessIdentity": "origin-access-identity/cloudfront/XXXXX"
      }
    }
  ],
  "DefaultCacheBehavior": {
    "TargetOriginId": "ALB",
    "ViewerProtocolPolicy": "redirect-to-https",
    "Compress": true,
    "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad" // CachingDisabled
  },
  "CacheBehaviors": [
    {
      "PathPattern": "/images/*",
      "TargetOriginId": "S3-Images",
      "ViewerProtocolPolicy": "redirect-to-https",
      "Compress": true,
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6" // CachingOptimized
    }
  ]
}
```

### IAM Roles and Policies

**EC2 Instance Role:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::civic-issues-images-*/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query",
        "dynamodb:Scan",
        "dynamodb:DeleteItem"
      ],
      "Resource": [
        "arn:aws:dynamodb:*:*:table/Issues",
        "arn:aws:dynamodb:*:*:table/Issues/index/*",
        "arn:aws:dynamodb:*:*:table/Comments",
        "arn:aws:dynamodb:*:*:table/Comments/index/*",
        "arn:aws:dynamodb:*:*:table/Votes",
        "arn:aws:dynamodb:*:*:table/Votes/index/*",
        "arn:aws:dynamodb:*:*:table/Users",
        "arn:aws:dynamodb:*:*:table/Users/index/*",
        "arn:aws:dynamodb:*:*:table/ReputationEvents",
        "arn:aws:dynamodb:*:*:table/ReputationEvents/index/*",
        "arn:aws:dynamodb:*:*:table/AuditTrail",
        "arn:aws:dynamodb:*:*:table/AuditTrail/index/*",
        "arn:aws:dynamodb:*:*:table/Translations",
        "arn:aws:dynamodb:*:*:table/SLAConfig"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": [
        "arn:aws:sqs:*:*:civic-issues-ml-processing-queue",
        "arn:aws:sqs:*:*:civic-issues-ml-processing-dlq"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "rekognition:DetectLabels",
        "rekognition:DetectModerationLabels"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "comprehend:DetectSentiment",
        "comprehend:DetectEntities",
        "comprehend:DetectKeyPhrases"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "transcribe:StartTranscriptionJob",
        "transcribe:GetTranscriptionJob"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "sagemaker:InvokeEndpoint"
      ],
      "Resource": [
        "arn:aws:sagemaker:*:*:endpoint/civic-issues-duplicate-detection",
        "arn:aws:sagemaker:*:*:endpoint/civic-issues-priority-prediction",
        "arn:aws:sagemaker:*:*:endpoint/civic-issues-department-routing"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "cognito-idp:AdminCreateUser",
        "cognito-idp:AdminAddUserToGroup",
        "cognito-idp:AdminGetUser",
        "cognito-idp:ListUsers"
      ],
      "Resource": "arn:aws:cognito-idp:*:*:userpool/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "es:ESHttpGet",
        "es:ESHttpPost",
        "es:ESHttpPut",
        "es:ESHttpDelete"
      ],
      "Resource": "arn:aws:es:*:*:domain/civic-issues/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

### Deployment Process

**User Data Script for EC2:**
```bash
#!/bin/bash
# Update system
yum update -y

# Install Node.js 20
curl -sL https://rpm.nodesource.com/setup_20.x | bash -
yum install -y nodejs

# Install PM2 globally
npm install -g pm2

# Create app directory
mkdir -p /opt/civic-issues
cd /opt/civic-issues

# Clone repository (or copy from S3)
# git clone https://github.com/your-org/civic-issues.git .

# Install dependencies
npm ci --only=production

# Build TypeScript
npm run build

# Start application with PM2
pm2 start dist/index.js --name civic-issues -i max

# Save PM2 configuration
pm2 save

# Setup PM2 to start on boot
pm2 startup systemd -u ec2-user --hp /home/ec2-user
```

**Environment Variables (stored in AWS Systems Manager Parameter Store):**
```bash
# Application
NODE_ENV=production
PORT=3000

# AWS Services
AWS_REGION=us-east-1
S3_BUCKET_NAME=civic-issues-images-prod

# Amazon SQS
SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/account-id/civic-issues-ml-processing-queue
SQS_DLQ_URL=https://sqs.us-east-1.amazonaws.com/account-id/civic-issues-ml-processing-dlq

# Amazon ElastiCache (Redis)
REDIS_URL=redis://civic-issues-redis.xxxxx.cache.amazonaws.com:6379
REDIS_PASSWORD=<stored-in-secrets-manager>

# Amazon Elasticsearch
ELASTICSEARCH_URL=https://civic-issues-es.us-east-1.es.amazonaws.com
ELASTICSEARCH_USER=<stored-in-secrets-manager>
ELASTICSEARCH_PASSWORD=<stored-in-secrets-manager>

# Amazon CloudFront
CLOUDFRONT_DOMAIN=d1234567890.cloudfront.net
CLOUDFRONT_DISTRIBUTION_ID=E1234567890ABC

# Amazon SageMaker
SAGEMAKER_DUPLICATE_DETECTION_ENDPOINT=civic-issues-duplicate-detection
SAGEMAKER_PRIORITY_PREDICTION_ENDPOINT=civic-issues-priority-prediction
SAGEMAKER_DEPARTMENT_ROUTING_ENDPOINT=civic-issues-department-routing

# Amazon Cognito
COGNITO_USER_POOL_ID=us-east-1_XXXXXXXXX
COGNITO_CLIENT_ID=XXXXXXXXXXXXXXXXXXXXXXXXXX
COGNITO_REGION=us-east-1

# Database
DYNAMODB_TABLE_PREFIX=prod-
RDS_HOST=civic-issues-db.xxxxx.us-east-1.rds.amazonaws.com
RDS_PORT=5432
RDS_DATABASE=civic_issues
RDS_USER=civic_app
RDS_PASSWORD=<stored-in-secrets-manager>

# Email
SENDGRID_API_KEY=<stored-in-secrets-manager>
SENDGRID_FROM_EMAIL=noreply@civicissues.com
# OR for Nodemailer
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=<stored-in-secrets-manager>
SMTP_PASS=<stored-in-secrets-manager>
EMAIL_FROM=noreply@civicissues.com

# Rate Limiting
RATE_LIMIT_SUBMISSIONS=10
RATE_LIMIT_VOTES=100

# ML Pipeline
ML_CONFIDENCE_THRESHOLD=0.7
DUPLICATE_SIMILARITY_THRESHOLD=0.7

# SLA Configuration
SLA_WARNING_THRESHOLD_PERCENT=20
SLA_CHECK_INTERVAL_MINUTES=15

# Multilingual Support
DEFAULT_LANGUAGE=en
SUPPORTED_LANGUAGES=en,es,fr,de,zh,ar,hi
GOOGLE_TRANSLATE_API_KEY=<stored-in-secrets-manager>
```

### CI/CD Pipeline

**GitHub Actions Workflow:**
```yaml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Build
        run: npm run build
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Create deployment package
        run: |
          zip -r deploy.zip dist/ node_modules/ package.json
      
      - name: Upload to S3
        run: |
          aws s3 cp deploy.zip s3://civic-issues-deployments/deploy-${{ github.sha }}.zip
      
      - name: Deploy to EC2 via CodeDeploy
        run: |
          aws deploy create-deployment \
            --application-name civic-issues \
            --deployment-group-name production \
            --s3-location bucket=civic-issues-deployments,key=deploy-${{ github.sha }}.zip,bundleType=zip
```

## Security Considerations

### Authentication and Authorization

**JWT Implementation:**
- Use bcrypt for password hashing (salt rounds: 12)
- Generate JWT tokens with short expiration (7 days)
- Implement refresh token mechanism (30 days)
- Store refresh tokens in DynamoDB with user association
- Validate JWT on every protected route
- Use HTTPS only in production

**Password Requirements:**
- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

### API Security

**Rate Limiting:**
- Implement per-IP rate limiting (express-rate-limit)
- Implement per-user rate limiting (stored in DynamoDB or ElastiCache)
- Different limits for different endpoints
- Return 429 with Retry-After header

**Input Validation:**
- Validate all inputs with Joi or Zod
- Sanitize user inputs to prevent XSS
- Validate file types and sizes before upload
- Validate GPS coordinates (valid ranges)
- Validate email formats

**CORS Configuration:**
```typescript
import cors from 'cors';

app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true,
  methods: ['GET', 'POST', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}));
```

### Data Security

**Sensitive Data:**
- Never log passwords or JWT secrets
- Hash passwords before storing (bcrypt)
- Encrypt sensitive environment variables
- Use HTTPS for all API communication
- Sanitize error messages (no stack traces in production)

**Database Security:**
- Use connection strings with authentication
- Limit database user permissions (principle of least privilege)
- Use IAM authentication for RDS (optional)
- Use VPC security groups to restrict database access
- Use PostgreSQL roles and permissions
- Regular backups (automated via AWS Backup or RDS snapshots)

**AWS Credentials:**
- Use IAM user with minimal permissions (Rekognition and Comprehend only)
- Never commit credentials to version control
- Rotate credentials regularly
- Use environment variables for credentials
- Consider AWS STS for temporary credentials

**Third-Party Services:**
- Use API keys with minimal permissions
- Rotate API keys regularly
- Monitor usage for anomalies
- Use test/sandbox modes for development

## Performance Optimization

### Caching Strategy

**In-Memory Caching:**
- Cache frequently accessed data (user profiles, routing rules)
- Use Node.js Map or LRU cache
- Optional: Use ElastiCache (Redis) for distributed caching across EC2 instances
- Cache TTL: 5-15 minutes depending on data

**CDN Caching:**
- CloudFront in front of S3 for image delivery
- CloudFront in front of ALB for API responses (selective caching)
- Cache static assets (CSS, JS) with long TTL
- Use ETags for cache validation

### Database Optimization

**DynamoDB:**
- Use appropriate GSIs for all query patterns
- Use projection to limit returned attributes
- Use batch operations for multiple items
- Monitor consumed capacity and adjust provisioning
- Use DynamoDB Accelerator (DAX) for read-heavy workloads (optional)
- Implement pagination with LastEvaluatedKey

**RDS PostgreSQL:**
- Use spatial indexes for geospatial queries
- Use EXPLAIN ANALYZE to optimize queries
- Use connection pooling (pg-pool)
- Partition large tables if needed
- Regular VACUUM and ANALYZE
- Use read replicas for analytics queries

### API Optimization

**Response Optimization:**
- Use compression middleware (gzip)
- Paginate large result sets (default: 20 items)
- Use cursor-based pagination for real-time data
- Return only necessary fields
- Use HTTP caching headers

**Async Processing:**
- Process AI analysis asynchronously (don't block submission)
- Use background jobs for heavy operations
- Consider SQS + Lambda for job processing
- Implement retry logic for failed jobs

## Scalability Considerations

### Horizontal Scaling

**Application Layer:**
- Stateless Express servers on EC2 (can scale horizontally)
- Auto Scaling Group automatically adds/removes instances
- Application Load Balancer distributes traffic
- Session data in JWT (no server-side sessions)
- Socket.io with Redis adapter for multi-instance support (ElastiCache)

**Database Layer:**
- DynamoDB: Automatically scales with on-demand billing or auto-scaling
- RDS PostgreSQL: Use read replicas for analytics queries
- Separate read and write operations
- Consider Aurora PostgreSQL for better scaling (optional)

### Vertical Scaling

**Resource Allocation:**
- Monitor CPU and memory usage via CloudWatch
- Increase EC2 instance size as needed
- Optimize Node.js heap size
- Use PM2 clustering to utilize all CPU cores
- Scale RDS instance class for database performance

### Cost Optimization

**AWS Services:**
- Monitor Rekognition and Comprehend usage via Cost Explorer
- Use batch processing where possible
- Cache AI results to avoid redundant calls
- Set up billing alerts and budgets
- Use S3 Intelligent-Tiering for automatic cost optimization
- Use DynamoDB on-demand billing for unpredictable workloads
- Use Reserved Instances or Savings Plans for EC2 (if predictable load)

**Storage:**
- S3: Use lifecycle policies to archive old images to Glacier
- DynamoDB: Archive old resolved issues using TTL
- RDS: Partition historical data
- Regular cleanup of orphaned data

**Compute:**
- Right-size EC2 instances based on actual usage
- Use Auto Scaling to match demand
- Monitor costs and optimize
- Consider Spot Instances for non-critical workloads
