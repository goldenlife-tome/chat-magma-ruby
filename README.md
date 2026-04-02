# magma-chat

An AI-powered conversational platform built with Ruby on Rails that enables dynamic, multi-turn conversations with customizable bots. magma-chat combines real-time web capabilities, vector-based semantic memory, and advanced AI integration to create an engaging chatbot experience.

## 🎯 Overview

magma-chat is a sophisticated platform that allows users to have meaningful, context-aware conversations with AI-powered bots. Each bot can have a unique personality, role, and set of memories that persist across conversations. The platform supports rich conversation features including full-text and semantic search, automatic analysis, observations about user patterns, and text-to-speech capabilities.

### Key Use Cases

- **AI-Powered Assistants**: Deploy bots with specialized expertise and personalities
- **Research & Exploration**: Conduct ongoing conversations with memory of previous interactions
- **Content Analysis**: Automatic conversation summaries, tagging, and follow-up suggestions
- **Interactive Learning**: Engage with bots that remember user preferences and learning patterns
- **Public Knowledge Sharing**: Share conversations publicly or keep them private

## ✨ Features

### Core Conversation Features
- 💬 **Multi-turn Conversations**: Extended dialogues with context awareness and memory
- 🔍 **Semantic Search**: Find conversations using both full-text and vector-based semantic search
- 🧠 **Long-term Memory**: Bots maintain memories across conversations using vector embeddings
- 📊 **Automatic Analysis**: Conversations are automatically analyzed for titles, summaries, tags, and follow-up questions
- 👀 **Observations**: The system makes observations about user patterns and preferences
- 🎤 **Text-to-Speech**: Convert bot messages to natural speech with configurable voice parameters
- 📱 **Real-time Updates**: Live message delivery and DOM updates via WebSockets

### Bot Capabilities
- 🎭 **Custom Personalities**: Each bot has a configurable directive/system prompt
- 🎪 **Roleplay Mode**: Bots can maintain character for specific roles
- 🔧 **Custom Tools**: Bots can be equipped with specialized tools
- 📝 **Shared Knowledge**: Cross-conversation message sharing for context and learning
- 🎯 **Configurable Parameters**: Token limits, response styles, auto-archive timing
- 🌍 **Multi-language Support**: Localization and timezone awareness

### Administrative Features
- 👥 **User Management**: View and manage users
- 🤖 **Bot Management**: Create, edit, and publish custom bots
- 💼 **Admin Dashboard**: Monitor conversations and system health
- 📈 **Performance Monitoring**: Integration with Scout APM and error tracking

## 🏗️ Architecture

```
┌─────────────────────────────────────┐
│         Frontend (Hotwire)          │
│   Turbo Rails + StimulusReflex      │
│   Tailwind CSS + Heroicons          │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Rails Application Server       │
│      (Puma / 7.1 Edge)              │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Controllers & Routes      │   │
│  │   - Conversations           │   │
│  │   - Bots                    │   │
│  │   - Messages                │   │
│  │   - Admin Dashboard         │   │
│  └─────────────────────────────┘   │
│                                     │
│  ┌─────────────────────────────┐   │
│  │   Models                    │   │
│  │   - User / Bot              │   │
│  │   - Conversation / Message  │   │
│  │   - Thought / Observation   │   │
│  │   - Thing (Domain Objects)  │   │
│  └─────────────────────────────┘   │
└──────────┬────────────┬─────────────┘
           │            │
    ┌──────▼────┐  ┌────▼──────┐
    │    Redis  │  │ PostgreSQL │
    │  Caching  │  │  Primary   │
    │  Sessions │  │  Database  │
    │  Action   │  │            │
    │  Cable    │  │  UUID PKs  │
    └───────────┘  │  JSONB     │
                   │  FT Search │
                   └───────────── ┘
           │
    ┌──────▼──────────┐
    │  Background     │
    │  Jobs (Sidekiq) │
    │                 │
    │  - Conversation │
    │  - Analysis     │
    │  - Observation  │
    │  - Remember     │
    │  - Timeout      │
    └────────┬────────┘
             │
    ┌────────▼──────────┐
    │ External Services │
    │                   │
    │ - OpenAI (GPT)    │
    │ - Eleven Labs TTS │
    │ - Marqo (Vectors) │
    │ - Google OAuth    │
    │ - Google Calendar │
    └───────────────────┘
```

## 🛠️ Tech Stack

### Core Framework
- **Ruby** 3.2.1
- **Rails** 7.1 (edge version)
- **PostgreSQL** 15 (database with full-text search)
- **Redis** 4.x (caching, sessions, job queue)

### Frontend
- **Hotwire** (Turbo Rails + Stimulus)
- **StimulusReflex** 3.5 (reactive components)
- **Tailwind CSS** (styling)
- **Heroicons** (icon library)
- **CableReady** 5.0 (Action Cable enhancements)

### AI & Machine Learning
- **OpenAI** (GPT models via ruby-openai)
- **Tiktoken_ruby** (token counting)
- **Marqo** (vector search and semantic storage)

### Job Processing & Async
- **Sidekiq** 7.x (background jobs with priority queues)
- **Action Cable** (WebSocket support)

### Authentication & External APIs
- **OmniAuth** + Google OAuth2 (authentication)
- **Google Calendar API** (timezone detection)
- **Eleven Labs** (text-to-speech)
- **HTTParty** (HTTP client for external APIs)

### Search & Indexing
- **pg_search** (PostgreSQL full-text search)
- **Marqo** (semantic/vector search)

### Monitoring & Error Tracking (Production)
- **Scout APM** (performance monitoring)
- **Honeybadger** (error tracking)
- **Judoscale** (Heroku autoscaling)

### Testing
- **RSpec** + rspec-rails
- **Capybara** (system testing)
- **Selenium WebDriver** (browser automation)
- **Factory Bot** (test data)
- **Faker** (fake data generation)

## 📋 Prerequisites

### System Requirements
- **Ruby** 3.2.1
- **PostgreSQL** 15+
- **Redis** 4+
- **Node.js** 18+ (for JavaScript bundling)

### Required External Services
- **Google OAuth Credentials** (API key + secret)
- **OpenAI API Key** (for GPT access)
- **Eleven Labs API Key** (for text-to-speech)
- **Marqo Instance** (for vector search, optional but recommended)

### Environment Variables
```bash
# Authentication
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
RAILS_MASTER_KEY=your_rails_credentials_key
SECRET_KEY_BASE=your_secret_key_base

# APIs
OPENAI_API_KEY=your_openai_api_key
XI_API_KEY=your_eleven_labs_api_key

# Infrastructure
DATABASE_URL=postgresql://user:password@localhost:5432/magma_chat_dev
REDIS_URL=redis://:password@localhost:6379/1
MARQO_URL=http://localhost:8000  # Optional

# Application
RAILS_ENV=development
RAILS_LOG_TO_STDOUT=true
PORT=3000
```

## 🚀 Installation

### Quick Start with Docker Compose

```bash
# Clone the repository
git clone <repository-url>
cd magma-chat

# Copy and configure environment
cp .env.example .env
# Edit .env with your API keys and credentials

# Start services (PostgreSQL, Redis)
docker-compose up -d

# Setup database
docker-compose exec web bin/setup

# Start the development server
docker-compose up

# Access the application
open http://localhost:3000
```

### Local Development Setup

```bash
# Install dependencies
bundle install

# Configure credentials
EDITOR=nano rails credentials:edit
# Add API keys and other secrets

# Create and setup database
rails db:create
rails db:migrate
rails db:seed

# Install JavaScript dependencies
bin/importmap pin --from=node_modules

# Start Tailwind CSS watcher (in separate terminal)
./bin/rails tailwindcss:watch

# Start the development server (in another terminal)
./bin/rails server

# Start Sidekiq for background jobs (in another terminal, optional)
bundle exec sidekiq

# Access the application
open http://localhost:3000
```

### Using Makefile (with Docker)

```bash
make db.setup      # Create, migrate, and seed database
make run           # Start all services
make db.migrate    # Run database migrations
make down          # Stop all services
make irb           # Open Rails console
```

## ⚙️ Configuration

### Database Setup

```bash
# Create database
rails db:create

# Run migrations
rails db:migrate

# Load seed data
rails db:seed
```

### Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable Google+ API and Google Calendar API
4. Create OAuth 2.0 credentials (Web application)
5. Set authorized redirect URI: `http://localhost:3000/auth/google_oauth2/callback`
6. Add credentials to `.env` or Rails credentials

### OpenAI Setup

1. Create an account at [OpenAI](https://openai.com/)
2. Generate an API key
3. Add to environment as `OPENAI_API_KEY`

### Eleven Labs Setup (Optional)

1. Create account at [Eleven Labs](https://elevenlabs.io/)
2. Generate API key
3. Add to environment as `XI_API_KEY`

### Marqo Vector Search (Optional)

1. Run Marqo using Docker or install locally
2. Set `MARQO_URL` environment variable
3. Marqo will automatically be used for semantic memory storage

### Sidekiq Configuration

Background jobs are configured with priority queues:

```yaml
# config/sidekiq.yml
:queues:
  - [high_priority_queue, 5]
  - [default, 3]
  - [low_priority_queue, 1]
```

Job types:
- **ConversationJob** (high priority): Process user messages and stream bot responses
- **AnalysisJob**: Generate conversation analysis (title, summary, tags, follow-ups)
- **ObservationJob**: Make observations about conversation patterns
- **MessageRememberJob**: Store important messages in vector database
- **MessageTimeoutJob**: Auto-archive inactive conversations

## 🧪 Testing

```bash
# Run all tests
bundle exec rspec

# Run specific test file
bundle exec rspec spec/models/conversation_spec.rb

# Run system tests (with browser)
bundle exec rspec spec/system/

# Run with coverage
COVERAGE=true bundle exec rspec

# Run tests in Docker
docker-compose exec web bundle exec rspec
```

## 📚 Usage

### Creating a Bot

1. Log in to the admin dashboard
2. Navigate to **Bots** → **New Bot**
3. Configure:
   - **Name**: Bot identifier
   - **Directive**: System prompt/personality
   - **Role**: Optional character role for roleplay
   - **Intro**: Welcome message
   - **Settings**: Token limit, auto-archive time, voice parameters
4. Click **Create Bot**
5. Click **Publish** to make available to users

### Starting a Conversation

1. Click **New Conversation**
2. Select a bot
3. Enter your first message
4. The bot will respond with streaming replies
5. Conversation is automatically analyzed after exchange

### Searching Conversations

- **Full-text Search**: Search by message content using `/search`
- **Semantic Search**: Find similar conversations by meaning (uses Marqo vector DB)

### Viewing Conversation Analysis

After a conversation has messages, analysis includes:
- **Title**: Auto-generated conversation title
- **Summary**: Brief overview of the conversation
- **Tags**: Auto-labeled topics
- **Follow-up Questions**: Suggested next questions

### Text-to-Speech

- Bot messages can be converted to speech
- Access via `/get/:message_id.mp3`
- Configure voice via bot settings (stability, similarity_boost)

## 🚢 Deployment

### Heroku Deployment

```bash
# Create Heroku app
heroku create magma-chat

# Add PostgreSQL addon
heroku addons:create heroku-postgresql:standard-0

# Set environment variables
heroku config:set GOOGLE_CLIENT_ID=xxx
heroku config:set GOOGLE_CLIENT_SECRET=xxx
heroku config:set OPENAI_API_KEY=xxx
heroku config:set XI_API_KEY=xxx
heroku config:set RAILS_MASTER_KEY=xxx

# Deploy
git push heroku main

# Run migrations
heroku run rails db:migrate

# Seed data
heroku run rails db:seed
```

### Docker Deployment

```bash
# Build image
docker build -t magma-chat:latest .

# Run container
docker run -p 3000:3000 \
  -e DATABASE_URL=... \
  -e REDIS_URL=... \
  -e OPENAI_API_KEY=... \
  magma-chat:latest
```

### MRSK Deployment

```bash
# Configure MRSK
bin/mrsk setup

# Deploy
bin/mrsk deploy

# Manage
bin/mrsk ssh web
bin/mrsk logs
```

### Environment Considerations

**Production Requirements:**
- Use managed PostgreSQL service (AWS RDS, Heroku, etc.)
- Use managed Redis service (Redis Cloud, AWS ElastiCache, Heroku)
- Configure Scout APM for performance monitoring
- Configure Honeybadger for error tracking
- Use CDN for static assets
- Enable HTTP/2 and compression in Puma
- Set appropriate Sidekiq worker counts based on load

## 🏛️ Project Structure

```
magma-chat/
├── app/
│   ├── controllers/      # Request handlers
│   │   ├── admin/        # Admin namespace
│   │   └── concerns/     # Shared controller logic
│   ├── models/           # Domain models
│   │   ├── agent.rb      # Bot base class
│   │   ├── bot.rb
│   │   ├── conversation.rb
│   │   ├── message.rb
│   │   ├── thought.rb    # Memory system base
│   │   ├── observation.rb
│   │   └── ...
│   ├── views/            # UI templates (Turbo Rails)
│   ├── jobs/             # Background jobs (Sidekiq)
│   ├── services/         # Business logic
│   ├── channels/         # WebSocket channels
│   └── reflexes/         # StimulusReflex components
├── config/
│   ├── routes.rb         # URL routing
│   ├── sidekiq.yml       # Job queue configuration
│   ├── prompts.yml       # System prompts
│   └── initializers/     # Application setup
├── db/
│   ├── migrate/          # Database migrations
│   ├── schema.rb         # Current schema
│   └── seeds.rb          # Seed data
├── spec/                 # Test suites
├── public/               # Static files
├── Dockerfile            # Docker image definition
├── docker-compose.yml    # Docker services
├── Procfile              # Production process definition
├── Procfile.dev          # Development processes
└── Gemfile               # Ruby dependencies
```

## 📖 Key Models & Relationships

### User (Human)
Represents an authenticated user. Owns conversations and sends messages.

```ruby
User
  ├─ has_many :conversations
  ├─ has_many :messages (as: :sender)
  └─ has_many :thoughts (observations about them)
```

### Bot (Agent subclass)
AI-powered conversation partner with configurable personality and memory.

```ruby
Bot
  ├─ has_many :conversations
  ├─ has_many :messages (as: :sender)
  ├─ has_many :thoughts (observations)
  └─ has_many :tools
```

### Conversation
A thread of messages between a user and a bot, with associated analysis.

```ruby
Conversation
  ├─ belongs_to :user
  ├─ belongs_to :bot
  ├─ has_many :messages
  ├─ includes :transcript (JSON)
  └─ includes :analysis (JSON - title, summary, tags, follow-ups)
```

### Message
Individual chat message, either from user or bot.

```ruby
Message
  ├─ belongs_to :conversation
  ├─ belongs_to :sender (polymorphic: Bot or User)
  ├─ has :properties (JSONB - voice settings, etc.)
  └─ has :rating (user feedback)
```

### Thought / Observation
Memory system using importance decay and vector embeddings.

```ruby
Thought (base)
  ├─ belongs_to :bot
  ├─ belongs_to :subject (polymorphic)
  ├─ has :importance_score (decays over time)
  └─ vectorizable via Marqo

Observation(Thought subclass)
  └─ Structured observations about user/conversation patterns
```

## 🔐 Security

- **Authentication**: Google OAuth 2.0
- **Session Storage**: Redis (encrypted)
- **Credentials**: Rails encrypted credentials and environment variables
- **CSRF Protection**: Rails CSRF tokens + OmniAuth CSRF protection
- **Authorization**: Role-based (admin vs user) via AdminConstraint
- **SQL Injection**: Rails ORM parameterized queries
- **XSS Protection**: Rails automatic output escaping + CSP headers

## 📊 Database Schema Highlights

- **UUID Primary Keys**: Non-sequential, distributed-friendly IDs
- **JSONB Columns**: Flexible configuration (settings, analysis, transcript)
- **Full-Text Search Indexes**: Fast content discovery
- **Polymorphic Associations**: Flexible relationships (sender can be User or Bot, subject can be any entity)
- **Single Table Inheritance (STI)**: Thought hierarchy (Observation, Responsibility)

## 🔄 Background Processing Pipeline

```
User Sends Message
        ↓
ConversationJob (high priority)
├─ Stream GPT response via WebSocket
├─ Save message to database
└─ Complete conversation exchange
        ↓
AnalysisJob (queued)
├─ Generate title (140 chars)
├─ Generate summary (280 chars)
├─ Extract tags
└─ Suggest follow-up questions
        ↓
ObservationJob (queued)
├─ Observe user patterns
├─ Observe conversation themes
└─ Update bot memory
        ↓
MessageRememberJob (queued)
├─ Identify important messages
├─ Generate embeddings
└─ Store in Marqo vector DB
        ↓
MessageTimeoutJob (scheduled)
└─ Auto-archive after configurable time
```

## 🐛 Development & Debugging

### Viewing Application Logs

```bash
# Local development
rails log:clear
tail -f log/development.log

# Docker
docker-compose logs -f web

# Heroku
heroku logs --tail
```

### Accessing the Rails Console

```bash
# Local
rails c

# Docker
docker-compose exec web rails c

# Heroku
heroku run rails c
```

### Monitoring Sidekiq

```bash
# In development (if running)
bundle exec sidekiq

# Web UI (if enabled)
# Access at http://localhost:3000/sidekiq
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Write tests for your changes
4. Ensure all tests pass (`bundle exec rspec`)
5. Commit your changes (`git commit -am 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Code Standards
- Follow [Ruby Style Guide](https://rubystyle.guide/)
- Use RSpec for testing (controllers, models, jobs)
- Add system tests for critical user workflows
- Document complex business logic
- Keep migrations reversible

## 📝 License

This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.

## 📞 Support & Community

- **Issues**: Report bugs via GitHub Issues
- **Discussions**: Share ideas in GitHub Discussions
- **Documentation**: Check out the [Wiki](wiki)

## 🗺️ Roadmap

Potential future enhancements:
- [ ] Multi-language bot responses
- [ ] Advanced agent orchestration (multi-bot conversations)
- [ ] Custom integration hooks for external APIs
- [ ] Advanced analytics dashboard
- [ ] Conversation sharing and collaboration
- [ ] Plugin system for extensibility
- [ ] Mobile application
- [ ] Voice input support

## 📚 Additional Resources

- [Rails Guides](https://guides.rubyonrails.org/)
- [Hotwire Documentation](https://hotwired.dev/)
- [StimulusReflex](https://docs.stimulusreflex.com/)
- [Sidekiq Documentation](https://github.com/sidekiq/sidekiq/wiki)
- [PostgreSQL Full-Text Search](https://www.postgresql.org/docs/current/textsearch.html)

---

**Last Updated**: April 2026

For the latest updates and information, please check the [project repository](https://github.com/your-org/magma-chat).
