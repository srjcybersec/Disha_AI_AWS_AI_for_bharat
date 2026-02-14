# Design Document: Disha-AI

## Overview

Disha-AI is an AI-powered Life Navigation system that transforms user life context into actionable opportunity pathways. The system is architected as a cloud-native microservices platform deployed on AWS, designed specifically for India's unique constraints: voice-first interaction, low bandwidth, multilingual support, and WhatsApp-first delivery.

### Why AI is Required

Traditional rule-based systems fail for this use case because:

1. **Context Complexity**: User context involves dozens of interrelated factors (age, education, location, income, skills, goals, family situation) that interact in non-linear ways. Rule-based systems would require thousands of brittle if-then rules that break with edge cases.

2. **Semantic Understanding**: Users describe their situations in natural language with varying levels of detail, ambiguity, and code-mixing (Hindi-English). AI models can extract structured meaning from unstructured input where regex patterns would fail.

3. **Opportunity Matching**: Matching users to opportunities requires understanding semantic similarity between user skills/goals and job requirements, not just keyword matching. A user with "computer knowledge" might be suitable for "IT support" roles even without exact keyword overlap.

4. **Personalization at Scale**: With millions of users and thousands of opportunities, the system must learn which matches work best for different user segments. ML models can identify patterns (e.g., "users from rural areas with 12th grade education succeed in X types of jobs") that would be impossible to manually encode.

5. **Language Flexibility**: Voice input with Indian accents, regional languages, and informal speech requires neural speech recognition and NLP models. Rule-based parsers cannot handle the linguistic diversity.

6. **Continuous Improvement**: The system learns from user feedback (accepted/rejected opportunities, completed actions) to improve recommendations over time—something rule-based systems cannot do.

However, AI is used judiciously: Core business logic (eligibility checks, document requirements) uses deterministic rules for transparency and reliability. AI handles the fuzzy, context-dependent parts: understanding user input, matching semantics, and personalization.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Interfaces"
        WA[WhatsApp Interface]
        WEB[Web Interface]
        VOICE[Voice Input]
    end
    
    subgraph "API Gateway Layer"
        APIGW[API Gateway]
        AUTH[Authentication Service]
    end
    
    subgraph "Core Services"
        PROFILE[Profile Service]
        DECISION[Decision Engine]
        RECOMMEND[Recommendation Engine]
        ACTION[Action Plan Service]
        NOTIFY[Notification Service]
    end
    
    subgraph "AI/ML Services"
        NLP[NLP Service]
        VOICE_PROC[Voice Processing Service]
        ML[ML Model Service]
    end
    
    subgraph "Data Services"
        OPP[Opportunity Service]
        SCHEME[Scheme Service]
        SKILL[Skill Service]
    end
    
    subgraph "Data Layer"
        USERDB[(User Database)]
        OPPDB[(Opportunity Database)]
        CACHE[(Redis Cache)]
        QUEUE[Message Queue]
    end
    
    subgraph "External Integrations"
        JOBS[Job Portals]
        GOV[Government APIs]
        EDU[Education Platforms]
    end
    
    WA --> APIGW
    WEB --> APIGW
    VOICE --> APIGW
    
    APIGW --> AUTH
    APIGW --> PROFILE
    APIGW --> DECISION
    APIGW --> ACTION
    
    PROFILE --> NLP
    PROFILE --> USERDB
    
    DECISION --> RECOMMEND
    DECISION --> ML
    DECISION --> OPP
    DECISION --> SCHEME
    DECISION --> SKILL
    
    RECOMMEND --> ML
    RECOMMEND --> CACHE
    
    ACTION --> NOTIFY
    ACTION --> USERDB
    
    NOTIFY --> QUEUE
    QUEUE --> WA
    
    OPP --> OPPDB
    OPP --> JOBS
    
    SCHEME --> OPPDB
    SCHEME --> GOV
    
    SKILL --> OPPDB
    SKILL --> EDU
    
    VOICE --> VOICE_PROC
    VOICE_PROC --> NLP
```

### Architecture Principles

1. **Microservices**: Each service has a single responsibility and can scale independently
2. **Event-Driven**: Services communicate via message queues for asynchronous processing
3. **API-First**: All services expose REST APIs with clear contracts
4. **Stateless Services**: Services don't maintain session state, enabling horizontal scaling
5. **Data Isolation**: Each service owns its data; cross-service queries use APIs
6. **Fail-Safe**: Graceful degradation when services are unavailable
7. **Observable**: Comprehensive logging, metrics, and tracing

## Components and Interfaces

### 1. API Gateway

**Responsibility**: Single entry point for all client requests, handles routing, rate limiting, and request validation.

**Key Functions**:
- Route requests to appropriate services
- Enforce rate limits (100 requests/minute per user)
- Validate JWT tokens
- Transform requests/responses for backward compatibility
- Compress responses for low bandwidth

**Technology**: AWS API Gateway with Lambda authorizers

**Interfaces**:
```
POST /api/v1/profile/create
POST /api/v1/profile/update
GET /api/v1/profile/{userId}
POST /api/v1/opportunities/discover
GET /api/v1/opportunities/{opportunityId}
POST /api/v1/action-plan/generate
GET /api/v1/action-plan/{userId}
POST /api/v1/action-plan/update-progress
POST /api/v1/feedback
POST /api/v1/voice/transcribe
```

### 2. Profile Service

**Responsibility**: Manages user profile creation, updates, and retrieval. Extracts structured data from unstructured user input.

**Key Functions**:
- Create User_Profile from text or voice input
- Extract structured fields (age, education, location, income, goals)
- Validate profile completeness
- Store and retrieve profiles
- Handle profile updates and versioning

**Technology**: Node.js/TypeScript service, PostgreSQL database

**Data Model**:
```typescript
interface UserProfile {
  userId: string;
  demographics: {
    age: number;
    gender?: string;
    location: {
      state: string;
      district: string;
      pincode: string;
      coordinates?: { lat: number; lon: number };
    };
  };
  education: {
    level: string; // "10th", "12th", "Graduate", "Postgraduate", "Dropout"
    field?: string;
    institution?: string;
    yearCompleted?: number;
  };
  economic: {
    incomeLevel: string; // "BPL", "Low", "Middle", "High"
    employmentStatus: string; // "Student", "Unemployed", "Informal", "Formal"
    familyIncome?: number;
  };
  skills: string[];
  goals: {
    primary: string; // "Job", "Education", "Skill Development", "Entrepreneurship"
    specific?: string; // Free text
    timeline?: string; // "Immediate", "3 months", "6 months", "1 year"
  };
  preferences: {
    language: string;
    communicationChannel: string; // "WhatsApp", "SMS", "Email"
  };
  metadata: {
    createdAt: Date;
    updatedAt: Date;
    completeness: number; // 0-100
  };
}
```

**Interfaces**:
- `POST /profile/create` - Create new profile from user input
- `PUT /profile/{userId}` - Update existing profile
- `GET /profile/{userId}` - Retrieve profile
- `POST /profile/extract` - Extract structured data from text (internal)

### 3. NLP Service

**Responsibility**: Natural language processing for user input understanding, entity extraction, and text analysis.

**Key Functions**:
- Extract entities (age, location, education, skills, goals) from free text
- Handle code-mixing (Hindi-English)
- Sentiment analysis for user feedback
- Text classification (query intent)
- Language detection

**Technology**: Python service using Hugging Face Transformers, spaCy

**Models**:
- **Entity Extraction**: Fine-tuned BERT model on Indian context data
- **Language Detection**: FastText language identifier
- **Intent Classification**: DistilBERT classifier
- **Translation**: IndicTrans2 for Indian languages

**Interfaces**:
- `POST /nlp/extract-entities` - Extract structured entities from text
- `POST /nlp/classify-intent` - Classify user query intent
- `POST /nlp/translate` - Translate text between languages
- `POST /nlp/detect-language` - Detect input language

### 4. Voice Processing Service

**Responsibility**: Transcribe voice input to text, handle Indian accents and languages.

**Key Functions**:
- Speech-to-text transcription
- Noise filtering
- Accent adaptation
- Confidence scoring
- Audio format conversion

**Technology**: Python service using Whisper (OpenAI) or Google Speech-to-Text API

**Interfaces**:
- `POST /voice/transcribe` - Transcribe audio to text
- `POST /voice/transcribe-streaming` - Real-time transcription
- `GET /voice/languages` - List supported languages

**Processing Pipeline**:
1. Receive audio (WAV, MP3, OGG)
2. Convert to standard format (16kHz, mono)
3. Apply noise reduction
4. Transcribe using Whisper model
5. Return text with confidence score
6. If confidence < 0.7, flag for clarification

### 5. Decision Engine

**Responsibility**: Core intelligence that matches user profiles to opportunities, schemes, and skills. Orchestrates recommendation generation.

**Key Functions**:
- Match User_Profile to opportunities
- Check scheme eligibility
- Identify skill gaps
- Rank and prioritize recommendations
- Generate explanations for recommendations

**Technology**: Python service with scikit-learn, pandas

**Matching Algorithm**:
```python
def match_opportunities(user_profile, opportunities):
    """
    Multi-factor matching algorithm
    """
    scored_opportunities = []
    
    for opp in opportunities:
        score = 0.0
        factors = {}
        
        # Location proximity (30% weight)
        distance = calculate_distance(user_profile.location, opp.location)
        factors['location'] = location_score(distance)
        score += factors['location'] * 0.30
        
        # Education match (25% weight)
        factors['education'] = education_match(user_profile.education, opp.requirements.education)
        score += factors['education'] * 0.25
        
        # Skill match (20% weight)
        factors['skills'] = skill_overlap(user_profile.skills, opp.requirements.skills)
        score += factors['skills'] * 0.20
        
        # Goal alignment (15% weight)
        factors['goals'] = goal_alignment(user_profile.goals, opp.category)
        score += factors['goals'] * 0.15
        
        # Income appropriateness (10% weight)
        factors['income'] = income_match(user_profile.economic, opp.salary)
        score += factors['income'] * 0.10
        
        scored_opportunities.append({
            'opportunity': opp,
            'score': score,
            'factors': factors
        })
    
    # Sort by score descending
    scored_opportunities.sort(key=lambda x: x['score'], reverse=True)
    
    return scored_opportunities
```

**Scheme Eligibility Logic**:
```python
def check_scheme_eligibility(user_profile, scheme):
    """
    Deterministic eligibility checking
    """
    eligible = True
    reasons = []
    
    # Age check
    if scheme.age_min and user_profile.demographics.age < scheme.age_min:
        eligible = False
        reasons.append(f"Minimum age is {scheme.age_min}")
    
    if scheme.age_max and user_profile.demographics.age > scheme.age_max:
        eligible = False
        reasons.append(f"Maximum age is {scheme.age_max}")
    
    # Income check
    if scheme.income_max and user_profile.economic.familyIncome > scheme.income_max:
        eligible = False
        reasons.append(f"Family income must be below {scheme.income_max}")
    
    # Education check
    if scheme.education_required:
        if not meets_education_requirement(user_profile.education, scheme.education_required):
            eligible = False
            reasons.append(f"Requires {scheme.education_required} education")
    
    # Location check
    if scheme.applicable_states:
        if user_profile.demographics.location.state not in scheme.applicable_states:
            eligible = False
            reasons.append(f"Not available in {user_profile.demographics.location.state}")
    
    return {
        'eligible': eligible,
        'reasons': reasons,
        'confidence': 1.0  # Deterministic rules have 100% confidence
    }
```

**Interfaces**:
- `POST /decision/match-opportunities` - Match user to opportunities
- `POST /decision/check-eligibility` - Check scheme eligibility
- `POST /decision/identify-skill-gaps` - Identify skill gaps
- `POST /decision/generate-recommendations` - Generate full recommendation set

### 6. Recommendation Engine

**Responsibility**: Ranks and personalizes recommendations using ML models trained on user feedback.

**Key Functions**:
- Rank opportunities by predicted user preference
- Personalize based on user segment
- Learn from user feedback
- A/B test recommendation strategies
- Explain recommendations

**Technology**: Python service with TensorFlow/PyTorch

**ML Model Architecture**:
- **Model Type**: Gradient Boosted Trees (XGBoost) for MVP
- **Features**: User demographics, education, location, opportunity attributes, historical interaction data
- **Target**: Binary classification (user will engage with opportunity: yes/no)
- **Training**: Weekly retraining on accumulated feedback data

**Post-MVP Enhancement**: Neural collaborative filtering for personalized recommendations

**Interfaces**:
- `POST /recommend/rank` - Rank list of opportunities
- `POST /recommend/personalize` - Personalize recommendations for user
- `POST /recommend/explain` - Generate explanation for recommendation
- `POST /recommend/feedback` - Record user feedback for model training

### 7. Opportunity Service

**Responsibility**: Manages opportunity data (jobs, education, skills) from external sources.

**Key Functions**:
- Ingest data from job portals, educational platforms
- Normalize and validate opportunity data
- Store in Opportunity_Database
- Provide search and filter APIs
- Mark expired opportunities as inactive
- Track data source quality

**Technology**: Node.js/TypeScript service, PostgreSQL database

**Data Model**:
```typescript
interface Opportunity {
  id: string;
  type: "Job" | "Education" | "Skill";
  title: string;
  description: string;
  provider: {
    name: string;
    type: string; // "Company", "Government", "NGO", "Educational Institution"
  };
  location: {
    state: string;
    district: string;
    pincode?: string;
    remote: boolean;
  };
  requirements: {
    education: string;
    skills: string[];
    experience?: string;
    ageMin?: number;
    ageMax?: number;
  };
  benefits: {
    salary?: { min: number; max: number; currency: string };
    stipend?: number;
    certification?: string;
    duration?: string;
  };
  application: {
    process: string;
    deadline?: Date;
    documentsRequired: string[];
    applicationUrl?: string;
  };
  metadata: {
    source: string;
    sourceId: string;
    createdAt: Date;
    updatedAt: Date;
    expiresAt?: Date;
    active: boolean;
    qualityScore: number;
  };
}
```

**Interfaces**:
- `GET /opportunities/search` - Search opportunities with filters
- `GET /opportunities/{id}` - Get opportunity details
- `POST /opportunities/ingest` - Ingest opportunities from external source (internal)
- `PUT /opportunities/{id}/status` - Update opportunity status (internal)

### 8. Scheme Service

**Responsibility**: Manages government scheme data and eligibility checking.

**Key Functions**:
- Maintain database of government schemes
- Provide scheme search and filtering
- Calculate eligibility for user profiles
- Track scheme deadlines and updates
- Generate document checklists

**Technology**: Node.js/TypeScript service, PostgreSQL database

**Data Model**:
```typescript
interface GovernmentScheme {
  id: string;
  name: string;
  nameLocal?: { [language: string]: string };
  description: string;
  benefits: string[];
  eligibility: {
    ageMin?: number;
    ageMax?: number;
    gender?: string[];
    incomeMax?: number;
    education?: string[];
    employmentStatus?: string[];
    category?: string[]; // SC, ST, OBC, General
    states?: string[];
    districts?: string[];
  };
  application: {
    process: string;
    documentsRequired: string[];
    applicationUrl: string;
    deadline?: Date;
    onlineAvailable: boolean;
  };
  ministry: string;
  level: "Central" | "State" | "District";
  metadata: {
    launchDate: Date;
    lastUpdated: Date;
    active: boolean;
    beneficiariesCount?: number;
  };
}
```

**Interfaces**:
- `GET /schemes/search` - Search schemes with filters
- `GET /schemes/{id}` - Get scheme details
- `POST /schemes/check-eligibility` - Check eligibility for user
- `GET /schemes/by-state/{state}` - Get schemes for specific state

### 9. Skill Service

**Responsibility**: Manages skill taxonomy, courses, and skill gap analysis.

**Key Functions**:
- Maintain skill taxonomy and relationships
- Provide course recommendations for skills
- Calculate skill gaps between user and opportunity
- Estimate learning time and difficulty
- Track skill demand trends

**Technology**: Node.js/TypeScript service, PostgreSQL database with graph capabilities

**Data Model**:
```typescript
interface Skill {
  id: string;
  name: string;
  category: string; // "Technical", "Soft", "Language", "Trade"
  level: "Beginner" | "Intermediate" | "Advanced";
  relatedSkills: string[]; // Skill IDs
  prerequisites: string[]; // Skill IDs
  demandScore: number; // 0-100
  avgLearningHours: number;
}

interface Course {
  id: string;
  title: string;
  provider: string;
  skillsTaught: string[]; // Skill IDs
  duration: string;
  cost: number;
  language: string[];
  format: "Online" | "Offline" | "Hybrid";
  certification: boolean;
  rating: number;
  url: string;
}
```

**Interfaces**:
- `GET /skills/search` - Search skills
- `GET /skills/{id}` - Get skill details
- `POST /skills/gap-analysis` - Analyze skill gaps
- `GET /skills/{id}/courses` - Get courses for skill
- `GET /skills/trending` - Get trending skills

### 10. Action Plan Service

**Responsibility**: Generates and manages 30-day action plans for users.

**Key Functions**:
- Generate structured action plans from recommendations
- Sequence tasks with dependencies
- Track user progress on action items
- Update plans based on user feedback
- Calculate completion percentage

**Technology**: Node.js/TypeScript service, PostgreSQL database

**Data Model**:
```typescript
interface ActionPlan {
  id: string;
  userId: string;
  generatedAt: Date;
  duration: number; // days
  goal: string;
  milestones: Milestone[];
  overallProgress: number; // 0-100
}

interface Milestone {
  id: string;
  day: number;
  title: string;
  description: string;
  type: "Apply" | "Learn" | "Document" | "Research" | "Contact";
  relatedOpportunityId?: string;
  relatedSkillId?: string;
  estimatedTime: number; // minutes
  status: "Pending" | "In Progress" | "Completed" | "Skipped";
  completedAt?: Date;
  dependencies: string[]; // Milestone IDs
}
```

**Plan Generation Algorithm**:
```python
def generate_action_plan(user_profile, recommendations, duration_days=30):
    """
    Generate sequenced action plan
    """
    plan = ActionPlan(userId=user_profile.userId, duration=duration_days)
    
    # Prioritize actions
    priority_queue = []
    
    # Add document gathering (early, as prerequisite)
    required_docs = get_required_documents(recommendations)
    if required_docs:
        priority_queue.append({
            'day': 1,
            'type': 'Document',
            'title': 'Gather required documents',
            'items': required_docs,
            'priority': 10
        })
    
    # Add skill development (early to mid)
    skill_gaps = recommendations.skill_gaps[:3]  # Top 3 skills
    for i, skill in enumerate(skill_gaps):
        priority_queue.append({
            'day': 3 + (i * 7),  # Spread over weeks
            'type': 'Learn',
            'title': f'Start learning {skill.name}',
            'skill': skill,
            'priority': 8
        })
    
    # Add job applications (mid to late)
    top_jobs = recommendations.jobs[:5]  # Top 5 jobs
    for i, job in enumerate(top_jobs):
        priority_queue.append({
            'day': 7 + (i * 4),  # Spread applications
            'type': 'Apply',
            'title': f'Apply to {job.title}',
            'opportunity': job,
            'priority': 9
        })
    
    # Add scheme applications (early to mid)
    eligible_schemes = recommendations.schemes[:3]
    for i, scheme in enumerate(eligible_schemes):
        priority_queue.append({
            'day': 5 + (i * 7),
            'type': 'Apply',
            'title': f'Apply for {scheme.name}',
            'scheme': scheme,
            'priority': 9
        })
    
    # Sort by priority and day
    priority_queue.sort(key=lambda x: (x['day'], -x['priority']))
    
    # Convert to milestones
    for item in priority_queue:
        milestone = create_milestone(item)
        plan.milestones.append(milestone)
    
    # Add weekly check-ins
    for week in range(1, duration_days // 7 + 1):
        plan.milestones.append({
            'day': week * 7,
            'type': 'Checkpoint',
            'title': f'Week {week} review',
            'description': 'Review progress and adjust plan'
        })
    
    return plan
```

**Interfaces**:
- `POST /action-plan/generate` - Generate action plan
- `GET /action-plan/{userId}` - Get user's action plan
- `PUT /action-plan/{planId}/milestone/{milestoneId}` - Update milestone status
- `GET /action-plan/{planId}/progress` - Get progress summary

### 11. Notification Service

**Responsibility**: Manages all user notifications via WhatsApp, SMS, and email.

**Key Functions**:
- Send WhatsApp messages via Twilio/Gupshup
- Schedule reminder notifications
- Handle notification preferences
- Track delivery status
- Support message templates in multiple languages

**Technology**: Node.js/TypeScript service, Redis for scheduling, AWS SQS for queuing

**Interfaces**:
- `POST /notify/send` - Send immediate notification
- `POST /notify/schedule` - Schedule future notification
- `GET /notify/status/{notificationId}` - Check delivery status
- `PUT /notify/preferences/{userId}` - Update notification preferences

### 12. WhatsApp Interface

**Responsibility**: Handles WhatsApp-specific integration for user interaction.

**Key Functions**:
- Receive incoming WhatsApp messages
- Parse user commands ("completed", "skip", "help", "status")
- Send formatted messages with action plan updates
- Handle media (voice notes)
- Manage conversation state

**Technology**: Node.js/TypeScript service, Twilio WhatsApp API or Gupshup

**Message Templates**:
```
Welcome Message:
"नमस्ते {name}! Welcome to Disha-AI 🎯
I'll help you find jobs, skills, and schemes.
Reply with your age, education, and location to start."

Action Plan Summary:
"Your 30-day plan is ready! 📋
✅ 3 job opportunities
✅ 2 skills to learn
✅ 1 government scheme
Reply 'VIEW' to see details."

Reminder:
"📌 Reminder: Today's task
{milestone_title}
Estimated time: {time} mins
Reply 'DONE' when complete."
```

**Interfaces**:
- `POST /whatsapp/webhook` - Receive incoming messages
- `POST /whatsapp/send` - Send outgoing message
- `GET /whatsapp/status/{messageId}` - Check message status

### 13. ML Model Service

**Responsibility**: Hosts and serves machine learning models for recommendation and personalization.

**Key Functions**:
- Serve trained ML models via API
- Handle model versioning
- A/B test model variants
- Monitor model performance
- Trigger model retraining

**Technology**: Python service with TensorFlow Serving or FastAPI

**Models**:
1. **Opportunity Ranking Model**: Predicts user engagement probability
2. **Skill Recommendation Model**: Suggests next skills to learn
3. **Churn Prediction Model**: Identifies users at risk of dropping off

**Interfaces**:
- `POST /ml/predict/engagement` - Predict user engagement with opportunity
- `POST /ml/predict/skills` - Predict skill recommendations
- `POST /ml/predict/churn` - Predict churn risk
- `GET /ml/models` - List available models and versions

## Data Models

### User Profile Schema (PostgreSQL)

```sql
CREATE TABLE user_profiles (
    user_id UUID PRIMARY KEY,
    age INTEGER NOT NULL,
    gender VARCHAR(20),
    state VARCHAR(100) NOT NULL,
    district VARCHAR(100) NOT NULL,
    pincode VARCHAR(10),
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    education_level VARCHAR(50) NOT NULL,
    education_field VARCHAR(100),
    education_year INTEGER,
    income_level VARCHAR(20) NOT NULL,
    employment_status VARCHAR(50) NOT NULL,
    family_income INTEGER,
    skills TEXT[], -- Array of skill names
    primary_goal VARCHAR(100) NOT NULL,
    specific_goal TEXT,
    goal_timeline VARCHAR(50),
    preferred_language VARCHAR(10) NOT NULL,
    communication_channel VARCHAR(20) NOT NULL,
    whatsapp_number VARCHAR(15),
    completeness INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    consent_given BOOLEAN NOT NULL DEFAULT FALSE,
    consent_date TIMESTAMP
);

CREATE INDEX idx_user_location ON user_profiles(state, district);
CREATE INDEX idx_user_education ON user_profiles(education_level);
CREATE INDEX idx_user_goal ON user_profiles(primary_goal);
```

### Opportunity Schema (PostgreSQL)

```sql
CREATE TABLE opportunities (
    opportunity_id UUID PRIMARY KEY,
    type VARCHAR(20) NOT NULL, -- Job, Education, Skill
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    provider_name VARCHAR(200) NOT NULL,
    provider_type VARCHAR(50) NOT NULL,
    state VARCHAR(100) NOT NULL,
    district VARCHAR(100),
    pincode VARCHAR(10),
    remote BOOLEAN DEFAULT FALSE,
    education_required VARCHAR(50),
    skills_required TEXT[],
    experience_required VARCHAR(50),
    age_min INTEGER,
    age_max INTEGER,
    salary_min INTEGER,
    salary_max INTEGER,
    application_process TEXT NOT NULL,
    application_deadline DATE,
    documents_required TEXT[],
    application_url VARCHAR(500),
    source VARCHAR(100) NOT NULL,
    source_id VARCHAR(100),
    active BOOLEAN NOT NULL DEFAULT TRUE,
    quality_score DECIMAL(3, 2) DEFAULT 0.5,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMP
);

CREATE INDEX idx_opp_type ON opportunities(type);
CREATE INDEX idx_opp_location ON opportunities(state, district);
CREATE INDEX idx_opp_active ON opportunities(active, expires_at);
CREATE INDEX idx_opp_education ON opportunities(education_required);
```

### Government Scheme Schema (PostgreSQL)

```sql
CREATE TABLE government_schemes (
    scheme_id UUID PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    name_hindi VARCHAR(200),
    description TEXT NOT NULL,
    benefits TEXT[] NOT NULL,
    age_min INTEGER,
    age_max INTEGER,
    gender_eligible VARCHAR(20)[],
    income_max INTEGER,
    education_eligible VARCHAR(50)[],
    employment_eligible VARCHAR(50)[],
    category_eligible VARCHAR(20)[], -- SC, ST, OBC, General
    states_applicable VARCHAR(100)[],
    districts_applicable VARCHAR(100)[],
    documents_required TEXT[] NOT NULL,
    application_process TEXT NOT NULL,
    application_url VARCHAR(500) NOT NULL,
    application_deadline DATE,
    online_available BOOLEAN DEFAULT TRUE,
    ministry VARCHAR(200) NOT NULL,
    level VARCHAR(20) NOT NULL, -- Central, State, District
    launch_date DATE,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    last_updated TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_scheme_state ON government_schemes(states_applicable);
CREATE INDEX idx_scheme_active ON government_schemes(active);
```

### Action Plan Schema (PostgreSQL)

```sql
CREATE TABLE action_plans (
    plan_id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES user_profiles(user_id),
    generated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    duration_days INTEGER NOT NULL DEFAULT 30,
    goal TEXT NOT NULL,
    overall_progress INTEGER NOT NULL DEFAULT 0,
    active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE milestones (
    milestone_id UUID PRIMARY KEY,
    plan_id UUID NOT NULL REFERENCES action_plans(plan_id),
    day_number INTEGER NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    type VARCHAR(20) NOT NULL, -- Apply, Learn, Document, Research, Contact
    related_opportunity_id UUID REFERENCES opportunities(opportunity_id),
    related_skill_id UUID,
    estimated_time_minutes INTEGER NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'Pending',
    completed_at TIMESTAMP,
    dependencies UUID[] -- Array of milestone_ids
);

CREATE INDEX idx_milestone_plan ON milestones(plan_id);
CREATE INDEX idx_milestone_status ON milestones(status);
```

### User Interaction Log (PostgreSQL)

```sql
CREATE TABLE user_interactions (
    interaction_id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES user_profiles(user_id),
    interaction_type VARCHAR(50) NOT NULL, -- view, apply, skip, complete, feedback
    entity_type VARCHAR(20) NOT NULL, -- opportunity, scheme, milestone
    entity_id UUID NOT NULL,
    feedback_score INTEGER, -- 1-5 rating
    feedback_text TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_interaction_user ON user_interactions(user_id, created_at);
CREATE INDEX idx_interaction_entity ON user_interactions(entity_type, entity_id);
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

**Consolidations Made:**
1. Requirements 2.2 and 12.1 both test that matching considers multiple factors - combined into one comprehensive property
2. Requirements 3.3 and 3.1 both test eligibility checking - combined into one property that verifies all criteria
3. Requirements 8.1 and 8.2 both test data optimization - kept separate as they test different aspects (API compression vs WhatsApp text)
4. Requirements 6.2, 6.3, 6.5 all test WhatsApp messaging - combined into comprehensive messaging property
5. Requirements 14.1, 14.2, 14.3 all test logging - combined into comprehensive logging property

**Properties Excluded:**
- Performance requirements (13.1-13.5, 7.1) - require load testing, not property testing
- ML training requirements (12.2, 12.4, 16.2-16.4, 18.4) - about model training, not runtime behavior
- Infrastructure requirements (10.2, 15.1-15.5) - architectural concerns, not functional properties
- Compliance requirements (10.5) - legal compliance, not programmatically testable
- Model quality requirements (1.2, 7.2, 7.4) - ML model performance, not deterministic properties

### Correctness Properties


**Property 1: Profile Creation Completeness**
*For any* valid user input containing age, education, location, income, and goals, creating a profile should produce a User_Profile object with all corresponding structured fields populated with correct data types.
**Validates: Requirements 1.1**

**Property 2: Incomplete Profile Detection**
*For any* user input missing critical fields (age, location, or primary goal), the system should identify the missing fields and not proceed to recommendation generation.
**Validates: Requirements 1.3**

**Property 3: Profile Storage Round-Trip**
*For any* created User_Profile, storing it and then retrieving it by user ID should return an equivalent profile with all fields preserved.
**Validates: Requirements 1.4**

**Property 4: Opportunity Generation for Complete Profiles**
*For any* complete User_Profile, when opportunities exist in the database, the Decision_Engine should return a non-empty list of opportunities.
**Validates: Requirements 2.1**

**Property 5: Multi-Factor Opportunity Matching**
*For any* User_Profile and set of opportunities, the matching algorithm should consider location proximity, education requirements, age eligibility, income criteria, skill requirements, and user goals, such that changing any of these factors in the profile affects which opportunities are matched.
**Validates: Requirements 2.2, 12.1**


**Property 6: Opportunity Ranking Order**
*For any* list of matched opportunities with different relevance scores, the returned list should be ordered by score in descending order (highest relevance first).
**Validates: Requirements 2.3**

**Property 7: Minimum Opportunities Per Category**
*For any* User_Profile, when the database contains at least 3 opportunities in each category (jobs, education, skills), the system should return at least 3 opportunities per category.
**Validates: Requirements 2.4**

**Property 8: Near-Match with Gap Explanation**
*For any* User_Profile that doesn't exactly match any opportunity, the system should still return near-match opportunities and include explanations of what gaps exist (e.g., missing skills, education requirements).
**Validates: Requirements 2.5**

**Property 9: Complete Scheme Eligibility Checking**
*For any* User_Profile and government scheme, the eligibility check should evaluate all applicable criteria (age, income, education, location, category, gender) and return only schemes where all criteria are satisfied.
**Validates: Requirements 3.1, 3.3**

**Property 10: Scheme Data Completeness**
*For any* government scheme returned to a user, the scheme object should contain all required fields: name, benefits, eligibility requirements, application process, and required documents.
**Validates: Requirements 3.2, 3.4**


**Property 11: Scheme Prioritization**
*For any* list of eligible schemes with different benefit values and deadlines, schemes should be ordered prioritizing higher benefit values and closer deadlines.
**Validates: Requirements 3.5**

**Property 12: Skill Gap Identification**
*For any* User_Profile and opportunity with skill requirements, the system should correctly identify which required skills are not present in the user's skill list.
**Validates: Requirements 4.1**

**Property 13: Skill Gap Course Recommendations**
*For any* identified skill gap, the system should recommend at least one course, certification, or training program that teaches that specific skill.
**Validates: Requirements 4.2**

**Property 14: Free Course Prioritization**
*For any* set of course recommendations for a skill, free or low-cost courses (cost < 1000 INR) should appear before expensive courses in the recommendation list.
**Validates: Requirements 4.3**

**Property 15: Skill Recommendation Metadata**
*For any* recommended skill, the recommendation should include estimated learning time in hours and difficulty level (Beginner/Intermediate/Advanced).
**Validates: Requirements 4.4**


**Property 16: Skill-to-Opportunity Linking**
*For any* recommended skill, the system should link it to at least one specific job opportunity that requires that skill and show the salary range for that opportunity.
**Validates: Requirements 4.5**

**Property 17: Action Plan Generation**
*For any* set of identified opportunities and skill gaps, the system should generate an Action_Plan with milestones distributed across 30 days (at least one milestone per week).
**Validates: Requirements 5.1**

**Property 18: Action Plan Task Specificity**
*For any* generated Action_Plan, each milestone should contain specific task descriptions that reference actual entities (job titles, course names, document types, scheme names).
**Validates: Requirements 5.2**

**Property 19: Task Dependency Ordering**
*For any* Action_Plan with task dependencies, tasks should be sequenced such that prerequisite tasks always have earlier day numbers than dependent tasks.
**Validates: Requirements 5.3**

**Property 20: Daily Time Constraint**
*For any* Action_Plan, the total estimated time for all milestones on any single day should not exceed 180 minutes (3 hours).
**Validates: Requirements 5.4**


**Property 21: Milestone Success Criteria**
*For any* milestone in an Action_Plan, the milestone object should include defined success criteria describing what "complete" means for that task.
**Validates: Requirements 5.5**

**Property 22: WhatsApp Notification Delivery**
*For any* generated Action_Plan for a user with WhatsApp opt-in, the system should send a WhatsApp message in the user's preferred language containing a summary of key milestones.
**Validates: Requirements 6.2, 6.5**

**Property 23: Reminder Scheduling**
*For any* Action_Plan with milestones, the system should schedule reminder notifications at appropriate intervals based on milestone day numbers.
**Validates: Requirements 6.3**

**Property 24: WhatsApp Command Processing**
*For any* recognized WhatsApp command ("completed", "skip", "help", "status"), the system should process the command and update the appropriate state (milestone status, help response, etc.).
**Validates: Requirements 6.4**

**Property 25: Low Confidence Clarification**
*For any* voice transcription with confidence score below 0.7, the system should prompt the user for clarification or offer a text input alternative.
**Validates: Requirements 7.3**


**Property 26: API Response Compression**
*For any* API response larger than 1KB, the response should include compression headers (gzip or brotli) and the compressed size should be smaller than the uncompressed size.
**Validates: Requirements 8.1**

**Property 27: WhatsApp Text-Only Messages**
*For any* WhatsApp notification sent by the system, the message should be text-only (no images, videos, or audio) unless explicitly configured otherwise for that message type.
**Validates: Requirements 8.2**

**Property 28: Lite Mode Data Reduction**
*For any* API request with lite mode enabled, the total data transferred should be at least 50% less than the same request in standard mode.
**Validates: Requirements 8.5**

**Property 29: Opportunity Data Validation**
*For any* opportunity being ingested into the system, the validation should verify that required fields (title, location, requirements, provider) are present and non-empty.
**Validates: Requirements 9.3**

**Property 30: Expired Opportunity Exclusion**
*For any* opportunity with an expiration date in the past or marked as inactive, the opportunity should not appear in recommendation results.
**Validates: Requirements 9.4**


**Property 31: Data Source Quality Prioritization**
*For any* set of opportunities from different sources with different quality scores, opportunities from higher-quality sources (score > 0.7) should be ranked higher than equivalent opportunities from lower-quality sources.
**Validates: Requirements 9.5**

**Property 32: User Data Deletion**
*For any* user deletion request, all personal information associated with that user ID should be removed from all tables (user_profiles, action_plans, user_interactions) within the system.
**Validates: Requirements 10.4**

**Property 33: Content Language Consistency**
*For any* user with a preferred language setting, all returned content (opportunities, schemes, action plans) should be in that language or include translations.
**Validates: Requirements 11.3**

**Property 34: Opportunity Translation**
*For any* opportunity with a description in a source language different from the user's preferred language, the system should provide a translated version of the description.
**Validates: Requirements 11.4**

**Property 35: Translation Fallback**
*For any* translation with confidence score below 0.6, the system should include both the translated text and the original text as fallback.
**Validates: Requirements 11.5**


**Property 36: Ambiguous Context Inference**
*For any* user input with ambiguous context (e.g., vague location, unclear education level), the system should make reasonable inferences and include explanations of what assumptions were made in the response.
**Validates: Requirements 12.3**

**Property 37: Resource Constraint Compliance**
*For any* User_Profile with stated constraints (maximum commute distance, income limitations, time availability), all recommended opportunities should comply with those constraints.
**Validates: Requirements 12.5**

**Property 38: Comprehensive Interaction Logging**
*For any* user interaction (profile creation, opportunity view, milestone completion, feedback submission), the system should create a log entry with interaction type, entity type, entity ID, user ID, and timestamp.
**Validates: Requirements 14.1, 14.2, 14.3**

**Property 39: Analytics Data Anonymization**
*For any* user data exported for analytics, the data should not contain personally identifiable information (name, phone number, exact address) while preserving aggregate demographic information (age range, state, education level).
**Validates: Requirements 14.5**

**Property 40: Non-Discriminatory Recommendations**
*For any* two User_Profiles that differ only in protected attributes (gender, caste, religion, disability status) but are otherwise identical, the recommended opportunities should be equivalent in quality and quantity.
**Validates: Requirements 16.1**


**Property 41: Recommendation Transparency**
*For any* recommendation response, the system should include an explanation of how the recommendations were generated, including which factors were considered and their relative weights.
**Validates: Requirements 16.5**

**Property 42: Top Opportunities for Offline**
*For any* User_Profile, the system should provide the top 10 highest-ranked opportunities in a format suitable for offline access (complete data, no external dependencies).
**Validates: Requirements 17.2**

**Property 43: Offline Availability Metadata**
*For any* content item (opportunity, scheme, action plan) in an API response, the response should include metadata indicating whether that content is available for offline access.
**Validates: Requirements 17.4**

**Property 44: Message Queuing for Delivery**
*For any* WhatsApp notification that fails to send due to connectivity issues, the message should be queued for retry and delivered when connectivity is restored.
**Validates: Requirements 17.5**

**Property 45: Opportunity Feedback Recording**
*For any* opportunity viewed by a user, the system should allow feedback ("relevant", "not relevant", "already applied") to be recorded and associated with that user-opportunity pair.
**Validates: Requirements 18.1**


**Property 46: Action Plan Feedback Recording**
*For any* Action_Plan, the system should allow users to provide feedback on usefulness and difficulty, and this feedback should be stored with the plan ID and user ID.
**Validates: Requirements 18.2**

**Property 47: Milestone Completion Feedback Prompt**
*For any* milestone marked as completed, the system should trigger a feedback prompt asking the user about their experience with that milestone.
**Validates: Requirements 18.3**

**Property 48: Feedback Improvement Communication**
*For any* feedback submitted by a user, the system response should include information about how user feedback improves recommendations (e.g., "Your feedback helps us learn which opportunities work best for users like you").
**Validates: Requirements 18.5**

## Error Handling

### Error Categories

1. **User Input Errors**
   - Invalid or malformed data
   - Missing required fields
   - Out-of-range values

2. **External Service Errors**
   - Job portal API failures
   - Government database unavailability
   - WhatsApp delivery failures

3. **System Errors**
   - Database connection failures
   - Service timeouts
   - ML model inference errors


### Error Handling Strategies

**User Input Errors:**
- Return 400 Bad Request with clear error message in user's language
- Specify which field is invalid and what format is expected
- Provide examples of valid input
- Never expose internal system details

**External Service Errors:**
- Implement circuit breaker pattern (fail fast after 3 consecutive failures)
- Return cached data when available
- Degrade gracefully (e.g., show fewer opportunities if one portal is down)
- Log errors for monitoring
- Retry with exponential backoff for transient failures

**System Errors:**
- Return 500 Internal Server Error with generic message to user
- Log detailed error information for debugging
- Alert operations team for critical errors
- Implement health checks for all services
- Use dead letter queues for failed async operations

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_PROFILE_DATA",
    "message": "कृपया अपनी उम्र 15 और 100 के बीच दर्ज करें",
    "message_en": "Please enter age between 15 and 100",
    "field": "age",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```


## Testing Strategy

### Dual Testing Approach

Disha-AI requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of profile creation, opportunity matching, scheme eligibility
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions (invalid data, service failures, timeouts)
- Integration points between services
- WhatsApp message formatting
- API contract validation

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs (48 properties defined above)
- Comprehensive input coverage through randomization
- Invariants that must be maintained (e.g., ranking order, data completeness)
- Round-trip properties (store/retrieve, translate/back-translate)
- Relationship properties (skill gaps, eligibility checking)

Together, unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework Selection:**
- **Python services**: Use Hypothesis library
- **Node.js/TypeScript services**: Use fast-check library

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each test must reference its design document property
- Tag format: `Feature: disha-ai, Property {number}: {property_text}`

**Example Property Test (Python/Hypothesis):**

```python
from hypothesis import given, strategies as st
import pytest

# Feature: disha-ai, Property 3: Profile Storage Round-Trip
@given(st.builds(UserProfile,
    age=st.integers(min_value=15, max_value=100),
    education_level=st.sampled_from(["10th", "12th", "Graduate"]),
    state=st.sampled_from(INDIAN_STATES),
    # ... other fields
))
def test_profile_storage_roundtrip(profile):
    """
    For any created User_Profile, storing it and then retrieving it 
    by user ID should return an equivalent profile with all fields preserved.
    """
    # Store profile
    stored_id = profile_service.create(profile)
    
    # Retrieve profile
    retrieved = profile_service.get(stored_id)
    
    # Assert equivalence
    assert retrieved.age == profile.age
    assert retrieved.education_level == profile.education_level
    assert retrieved.state == profile.state
    # ... assert all fields
```


**Example Property Test (TypeScript/fast-check):**

```typescript
import fc from 'fast-check';
import { describe, it, expect } from '@jest/globals';

// Feature: disha-ai, Property 6: Opportunity Ranking Order
describe('Opportunity Ranking', () => {
  it('should return opportunities ordered by score descending', () => {
    fc.assert(
      fc.property(
        fc.array(fc.record({
          id: fc.uuid(),
          title: fc.string(),
          score: fc.float({ min: 0, max: 1 })
        }), { minLength: 2, maxLength: 20 }),
        (opportunities) => {
          const ranked = recommendationEngine.rank(opportunities);
          
          // Verify descending order
          for (let i = 0; i < ranked.length - 1; i++) {
            expect(ranked[i].score).toBeGreaterThanOrEqual(ranked[i + 1].score);
          }
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Unit Testing Strategy

**Coverage Targets:**
- 80% code coverage for business logic
- 100% coverage for eligibility checking and validation logic
- Focus on edge cases that property tests might miss

**Key Unit Test Areas:**
1. Profile validation (invalid ages, malformed locations)
2. Scheme eligibility edge cases (boundary ages, income thresholds)
3. WhatsApp message formatting (character limits, emoji handling)
4. Error handling (service timeouts, invalid responses)
5. Date handling (deadline calculations, timezone conversions)

