# Requirements Document: Disha-AI

## Introduction

Disha-AI is an AI-powered Life Navigation system designed specifically for India (Bharat) to help underserved populations discover personalized pathways to economic opportunity. The system addresses the critical gap between available opportunities (jobs, education, government schemes) and the people who need them most—students, dropouts, informal workers, and rural youth who lack access to career guidance and opportunity discovery tools.

Unlike traditional chatbots, Disha-AI functions as a decision engine that converts a user's life context into structured, actionable journeys. Users provide basic information through voice or text (age, education, location, income background, goals), and the system generates personalized recommendations including nearby jobs, skills to learn, relevant government schemes, required documents, and 30-day action plans with WhatsApp reminders.

The system is designed for India's unique constraints: voice-first interaction, WhatsApp-first delivery, low bandwidth optimization, and multilingual support. It targets MVP deployment on AWS with a modular microservice architecture that can scale to millions of users.

## Problem Statement

Millions of Indians face barriers to economic opportunity not due to lack of opportunities, but due to:
- Lack of awareness about available jobs, schemes, and education paths
- No personalized guidance based on individual context
- Complex application processes and documentation requirements
- Language and literacy barriers
- Limited internet access and digital literacy
- Fragmented information across multiple government and private sources

Disha-AI solves this by providing a single, accessible entry point that understands user context and generates personalized, actionable pathways.

## Goals & Objectives

1. Enable underserved Indians to discover relevant opportunities based on their unique life context
2. Reduce time from opportunity discovery to action from weeks to days
3. Increase awareness and uptake of government schemes among target populations
4. Provide voice-first, low-bandwidth access to opportunity navigation
5. Deliver actionable 30-day plans rather than generic advice
6. Support users through WhatsApp reminders and follow-ups
7. Build a scalable, privacy-respecting system that can serve millions

## Target Users

**Primary Users:**
- Students (10th-12th grade, college) seeking education and career paths
- School dropouts looking for skill development and employment
- Informal workers seeking formal employment or upskilling
- Rural youth with limited access to career guidance
- First-generation job seekers from low-income backgrounds

**User Characteristics:**
- Age range: 15-35 years
- Education: 8th grade to graduate level
- Digital literacy: Basic to intermediate
- Primary language: Hindi, regional languages (English as secondary)
- Device access: Primarily smartphones with limited data plans
- Preferred communication: Voice input, WhatsApp messaging

## Glossary

- **Disha_AI_System**: The complete AI Life Navigation platform
- **User_Profile**: Digital representation of user's life context (age, education, location, income, goals)
- **Life_Journey**: Structured pathway containing opportunities, skills, schemes, and action steps
- **Opportunity**: Job opening, educational program, or skill development course
- **Scheme**: Government welfare or development program
- **Action_Plan**: 30-day structured plan with specific steps and milestones
- **Decision_Engine**: AI component that matches user profiles to opportunities
- **Recommendation_Engine**: Component that ranks and prioritizes opportunities
- **Profile_Builder**: Component that constructs User_Profile from user inputs
- **WhatsApp_Interface**: Communication channel for user interaction and reminders
- **Voice_Processor**: Component that handles voice input transcription and processing
- **Opportunity_Database**: Repository of jobs, schemes, and educational opportunities
- **Context_Extractor**: Component that derives structured data from user inputs

## Requirements

### Requirement 1: User Profile Creation

**User Story:** As a first-time user, I want to provide my basic information through voice or text, so that the system can understand my life context and generate relevant recommendations.

#### Acceptance Criteria

1. WHEN a user provides age, education level, location, income background, and goals, THE Profile_Builder SHALL create a User_Profile with structured data
2. WHEN a user provides input via voice, THE Voice_Processor SHALL transcribe the audio to text with accuracy suitable for Indian accents and languages
3. WHEN a user provides incomplete information, THE System SHALL prompt for missing critical fields before generating recommendations
4. WHEN a User_Profile is created, THE System SHALL store it securely with user consent
5. WHERE voice input is used, THE System SHALL support Hindi and at least 3 major regional languages (Tamil, Telugu, Bengali)

### Requirement 2: Opportunity Discovery

**User Story:** As a user, I want to discover relevant jobs, educational programs, and skill development opportunities based on my profile, so that I can find pathways that match my context.

#### Acceptance Criteria

1. WHEN a User_Profile is complete, THE Decision_Engine SHALL generate a list of relevant opportunities from the Opportunity_Database
2. WHEN matching opportunities, THE System SHALL consider location proximity, education requirements, age eligibility, and income criteria
3. WHEN multiple opportunities match, THE Recommendation_Engine SHALL rank them by relevance score
4. THE System SHALL return at least 3 opportunities per category (jobs, education, skills) when available
5. WHEN no exact matches exist, THE System SHALL provide near-match opportunities with explanation of gaps

### Requirement 3: Government Scheme Identification

**User Story:** As a user, I want to know which government schemes I am eligible for, so that I can access financial support and benefits.

#### Acceptance Criteria

1. WHEN a User_Profile is analyzed, THE Decision_Engine SHALL identify all government schemes matching eligibility criteria
2. WHEN presenting schemes, THE System SHALL include scheme name, benefits, eligibility requirements, and application process
3. THE System SHALL check eligibility against age, income, education, location, caste/category, and gender criteria
4. WHEN a scheme requires documentation, THE System SHALL list all required documents
5. THE System SHALL prioritize schemes by potential benefit value and application deadline proximity

### Requirement 4: Skill Gap Analysis and Recommendations

**User Story:** As a user, I want to know what skills I need to learn to access better opportunities, so that I can focus my learning efforts effectively.

#### Acceptance Criteria

1. WHEN analyzing opportunities, THE Decision_Engine SHALL identify skill gaps between User_Profile and opportunity requirements
2. WHEN skill gaps exist, THE System SHALL recommend specific courses, certifications, or training programs
3. THE System SHALL prioritize free or low-cost skill development options
4. WHEN recommending skills, THE System SHALL estimate learning time and difficulty level
5. THE System SHALL link skills to specific job opportunities showing potential salary improvement

### Requirement 5: Action Plan Generation

**User Story:** As a user, I want a clear 30-day action plan with specific steps, so that I can make progress toward my goals without feeling overwhelmed.

#### Acceptance Criteria

1. WHEN opportunities are identified, THE System SHALL generate a 30-day Action_Plan with daily or weekly milestones
2. THE Action_Plan SHALL include specific tasks such as "Apply to X job", "Complete Y course module", "Gather Z documents"
3. THE System SHALL sequence tasks in logical order considering dependencies and deadlines
4. WHEN generating plans, THE System SHALL account for realistic time constraints (e.g., 2-3 hours per day)
5. THE Action_Plan SHALL include success criteria for each milestone

### Requirement 6: WhatsApp Integration and Reminders

**User Story:** As a user, I want to receive reminders and updates via WhatsApp, so that I stay on track with my action plan without needing to check a separate app.

#### Acceptance Criteria

1. WHEN a User_Profile is created, THE System SHALL request WhatsApp opt-in for notifications
2. WHEN an Action_Plan is generated, THE WhatsApp_Interface SHALL send a summary message with key milestones
3. THE System SHALL send reminder messages at appropriate intervals (daily, weekly, or milestone-based)
4. WHEN a user responds to WhatsApp messages, THE System SHALL process simple commands (e.g., "completed", "skip", "help")
5. THE WhatsApp_Interface SHALL support message delivery in user's preferred language

### Requirement 7: Voice Input Processing

**User Story:** As a user with limited typing ability, I want to provide information through voice, so that I can use the system without literacy barriers.

#### Acceptance Criteria

1. WHEN a user provides voice input, THE Voice_Processor SHALL transcribe audio to text within 3 seconds
2. THE Voice_Processor SHALL handle Indian English accents and code-mixing (Hindi-English)
3. WHEN transcription confidence is low, THE System SHALL ask for clarification or offer text input alternative
4. THE Voice_Processor SHALL filter background noise common in Indian environments (traffic, crowds)
5. THE System SHALL support voice input for all critical user interactions (profile creation, goal setting, queries)

### Requirement 8: Low Bandwidth Optimization

**User Story:** As a user with limited mobile data, I want the system to work efficiently on slow connections, so that I can access opportunities without high data costs.

#### Acceptance Criteria

1. THE System SHALL compress all API responses to minimize data transfer
2. WHEN sending content via WhatsApp, THE System SHALL use text-based messages rather than rich media by default
3. THE System SHALL cache frequently accessed data (schemes, common opportunities) on the client side
4. WHEN voice input is used, THE System SHALL use efficient audio codecs to minimize upload size
5. THE System SHALL provide a "lite mode" that reduces data usage by 50% compared to standard mode

### Requirement 9: Opportunity Data Management

**User Story:** As a system administrator, I want to maintain up-to-date information on jobs, schemes, and educational opportunities, so that users receive accurate and current recommendations.

#### Acceptance Criteria

1. THE System SHALL integrate with job portals, government scheme databases, and educational institution APIs
2. WHEN opportunity data is updated, THE System SHALL refresh the Opportunity_Database within 24 hours
3. THE System SHALL validate opportunity data for completeness (title, location, requirements, deadline)
4. WHEN opportunities expire or close, THE System SHALL mark them as inactive and exclude from recommendations
5. THE System SHALL track data source reliability and prioritize high-quality sources

### Requirement 10: Privacy and Data Security

**User Story:** As a user, I want my personal information to be protected, so that I can trust the system with sensitive life details.

#### Acceptance Criteria

1. WHEN collecting user data, THE System SHALL obtain explicit consent with clear privacy policy
2. THE System SHALL encrypt all User_Profile data at rest and in transit
3. THE System SHALL not share user data with third parties without explicit user permission
4. WHEN a user requests data deletion, THE System SHALL remove all personal information within 7 days
5. THE System SHALL comply with Indian data protection regulations (Digital Personal Data Protection Act)

### Requirement 11: Multilingual Support

**User Story:** As a non-English speaker, I want to interact with the system in my native language, so that I can fully understand recommendations and instructions.

#### Acceptance Criteria

1. THE System SHALL support Hindi and English as primary languages
2. WHERE regional language support is enabled, THE System SHALL support Tamil, Telugu, Bengali, and Marathi
3. WHEN a user selects a language, THE System SHALL present all content (opportunities, schemes, action plans) in that language
4. THE System SHALL translate opportunity descriptions from source language to user's preferred language
5. WHEN translation quality is uncertain, THE System SHALL provide original text as fallback

### Requirement 12: Decision Engine Intelligence

**User Story:** As a user, I want recommendations that truly understand my context and constraints, so that I receive realistic and achievable opportunities.

#### Acceptance Criteria

1. WHEN matching opportunities, THE Decision_Engine SHALL consider multiple factors: location distance, education match, skill requirements, income level, and user goals
2. THE Decision_Engine SHALL use machine learning models to improve matching accuracy over time
3. WHEN user context is ambiguous, THE Decision_Engine SHALL make reasonable inferences and explain assumptions
4. THE System SHALL learn from user feedback (accepted/rejected opportunities) to refine future recommendations
5. THE Decision_Engine SHALL avoid recommending opportunities that require resources beyond user's stated constraints

### Requirement 13: Scalability and Performance

**User Story:** As a system operator, I want the platform to handle millions of users efficiently, so that we can serve India's population at scale.

#### Acceptance Criteria

1. THE System SHALL support at least 10,000 concurrent users during MVP phase
2. WHEN user load increases, THE System SHALL auto-scale compute resources to maintain performance
3. THE System SHALL respond to user queries within 5 seconds for 95% of requests
4. THE System SHALL process voice input and generate recommendations within 10 seconds end-to-end
5. THE System SHALL maintain 99.5% uptime during business hours (6 AM - 10 PM IST)

### Requirement 14: Monitoring and Analytics

**User Story:** As a product manager, I want to track system usage and user outcomes, so that I can measure impact and improve the system.

#### Acceptance Criteria

1. THE System SHALL log all user interactions (profile creation, opportunity views, action plan progress)
2. THE System SHALL track key metrics: user registrations, opportunities discovered, action plans completed, scheme applications initiated
3. WHEN errors occur, THE System SHALL log error details and alert the operations team
4. THE System SHALL generate weekly reports on system performance and user engagement
5. THE System SHALL anonymize user data for analytics while preserving utility

### Requirement 15: Modular Architecture

**User Story:** As a developer, I want a modular system architecture, so that components can be developed, tested, and scaled independently.

#### Acceptance Criteria

1. THE System SHALL implement microservices architecture with clear service boundaries
2. WHEN a service fails, THE System SHALL isolate the failure and maintain functionality in other services
3. THE System SHALL use API contracts between services to enable independent development
4. THE System SHALL deploy services independently without requiring full system redeployment
5. THE System SHALL use message queues for asynchronous communication between services

### Requirement 16: Responsible AI and Fairness

**User Story:** As a user from any background, I want to receive fair and unbiased recommendations, so that my opportunities are not limited by algorithmic discrimination.

#### Acceptance Criteria

1. THE Decision_Engine SHALL not discriminate based on gender, caste, religion, or disability status
2. WHEN training machine learning models, THE System SHALL use balanced datasets representing diverse Indian populations
3. THE System SHALL regularly audit recommendation outputs for bias across demographic groups
4. WHEN bias is detected, THE System SHALL adjust algorithms to ensure equitable opportunity distribution
5. THE System SHALL provide transparency about how recommendations are generated

### Requirement 17: Offline Capability

**User Story:** As a user in an area with intermittent connectivity, I want to access my action plan and saved opportunities offline, so that connectivity issues don't block my progress.

#### Acceptance Criteria

1. WHEN a user downloads their Action_Plan, THE System SHALL enable offline access to plan details
2. THE System SHALL cache user's top 10 opportunities for offline viewing
3. WHEN connectivity is restored, THE System SHALL sync user progress and updates
4. THE System SHALL indicate which content is available offline vs. requires connection
5. WHERE WhatsApp is used, THE System SHALL queue messages for delivery when connection is available

### Requirement 18: Feedback and Iteration

**User Story:** As a user, I want to provide feedback on recommendations, so that the system learns and improves for me and others.

#### Acceptance Criteria

1. WHEN viewing opportunities, THE System SHALL allow users to mark them as "relevant", "not relevant", or "already applied"
2. THE System SHALL collect feedback on action plan usefulness and difficulty
3. WHEN users complete milestones, THE System SHALL ask for brief feedback on the experience
4. THE System SHALL use feedback data to retrain recommendation models monthly
5. THE System SHALL show users how their feedback improves the system

## MVP Scope

The Minimum Viable Product will include:

1. User profile creation via text and voice (Hindi and English only)
2. Job opportunity discovery based on location, education, and skills
3. Government scheme identification for top 20 national schemes
4. Basic skill gap analysis with course recommendations
5. 30-day action plan generation
6. WhatsApp integration for reminders (text only)
7. Web-based admin interface for opportunity data management
8. AWS deployment with basic auto-scaling
9. Core decision engine with rule-based matching (ML enhancements post-MVP)
10. Privacy-compliant data storage and user consent management

**Explicitly Out of Scope for MVP:**
- Regional language support beyond Hindi/English
- Advanced ML-based personalization
- Mobile app (WhatsApp and web only)
- Integration with more than 5 job portals
- Video content or rich media
- Peer networking or community features
- Payment processing for courses
- Direct application submission to employers

## Success Metrics

1. **User Adoption**: 10,000 registered users within 3 months of launch
2. **Engagement**: 60% of users complete profile creation
3. **Action Plan Completion**: 30% of users complete at least 50% of their 30-day plan
4. **Opportunity Discovery**: Average 5 relevant opportunities per user
5. **Scheme Awareness**: 40% of users discover at least 1 eligible government scheme
6. **Response Time**: 95% of queries resolved within 5 seconds
7. **User Satisfaction**: 4+ star rating from 70% of users
8. **Retention**: 40% of users return within 7 days

## Future Enhancements

1. Regional language expansion (10+ languages)
2. Advanced ML models for personalized recommendations
3. Integration with 50+ job portals and educational institutions
4. Peer mentorship and community features
5. Direct application submission and tracking
6. Video tutorials and skill assessments
7. Partnership with employers for direct hiring
8. Expansion to financial literacy and entrepreneurship guidance
9. Mobile app with offline-first architecture
10. Integration with Aadhaar for scheme eligibility verification
11. AI-powered interview preparation and resume building
12. Real-time job market insights and salary benchmarking
