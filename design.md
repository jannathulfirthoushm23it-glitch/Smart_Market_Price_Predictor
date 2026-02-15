# Design Document: Smart Market Price Predictor

## Overview

The Smart Market Price Predictor is a cloud-based agricultural decision support system with a mobile-first architecture. The system consists of three main subsystems:

1. **Price Prediction Engine**: An AI/ML service that analyzes historical data to forecast crop prices and generate selling strategies
2. **Farm2Function Connect Marketplace**: A real-time matching and notification system connecting farmers with bulk buyers
3. **Mobile Client**: A progressive web application optimized for low-bandwidth rural connectivity with offline capabilities

The system prioritizes simplicity, accessibility, and reliability for users in rural areas with limited technical literacy and intermittent internet connectivity.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        PWA[Progressive Web App]
        SMS[SMS Gateway]
    end
    
    subgraph "API Gateway Layer"
        API[API Gateway]
        Auth[Authentication Service]
    end
    
    subgraph "Application Layer"
        UserSvc[User Service]
        PredSvc[Prediction Service]
        MktSvc[Marketplace Service]
        NotifSvc[Notification Service]
        AnalyticsSvc[Analytics Service]
    end
    
    subgraph "ML Layer"
        PriceML[Price Prediction Model]
        TransportML[Transport Cost Model]
        MatchML[Matching Algorithm]
    end
    
    subgraph "Data Layer"
        PrimaryDB[(Primary Database)]
        CacheDB[(Cache/Redis)]
        TimeSeriesDB[(Time Series DB)]
        BlobStorage[Blob Storage]
    end
    
    subgraph "External Services"
        WeatherAPI[Weather API]
        MandiAPI[Mandi Price API]
        MapsAPI[Maps API]
    end
    
    PWA --> API
    SMS --> NotifSvc
    API --> Auth
    Auth --> UserSvc
    Auth --> PredSvc
    Auth --> MktSvc
    Auth --> NotifSvc
    Auth --> AnalyticsSvc
    
    PredSvc --> PriceML
    PredSvc --> TransportML
    MktSvc --> MatchML
    
    UserSvc --> PrimaryDB
    MktSvc --> PrimaryDB
    PredSvc --> TimeSeriesDB
    NotifSvc --> CacheDB
    AnalyticsSvc --> TimeSeriesDB
    
    PriceML --> TimeSeriesDB
    PriceML --> WeatherAPI
    PriceML --> MandiAPI
    TransportML --> MapsAPI
```

### Technology Stack

**Frontend:**
- Progressive Web App (PWA) using React or Vue.js
- Service Workers for offline caching
- IndexedDB for local data storage
- Responsive design with mobile-first approach
- Web Speech API for voice navigation

**Backend:**
- API Gateway: Node.js with Express or Python FastAPI
- Microservices: Python (for ML services) and Node.js (for real-time services)
- Message Queue: RabbitMQ or Apache Kafka for async processing
- WebSocket: Socket.io for real-time notifications

**ML/AI:**
- Python with scikit-learn, TensorFlow, or PyTorch
- Time series forecasting: ARIMA, LSTM, or Prophet
- Feature engineering: pandas, numpy

**Data Storage:**
- Primary Database: PostgreSQL with PostGIS for location data
- Time Series Database: InfluxDB or TimescaleDB
- Cache: Redis for session management and real-time data
- Blob Storage: AWS S3 or Azure Blob for images and documents

**Infrastructure:**
- Cloud Platform: AWS, Azure, or Google Cloud
- Container Orchestration: Kubernetes or Docker Swarm
- CDN: CloudFlare for static asset delivery
- Monitoring: Prometheus + Grafana

## Components and Interfaces

### 1. User Service

**Responsibilities:**
- User registration and authentication
- Profile management
- Role-based access control
- User preferences and settings

**Interfaces:**

```typescript
interface UserService {
  // Registration and authentication
  registerUser(userData: UserRegistration): Promise<User>
  authenticateUser(credentials: Credentials): Promise<AuthToken>
  refreshToken(token: string): Promise<AuthToken>
  
  // Profile management
  getUserProfile(userId: string): Promise<UserProfile>
  updateUserProfile(userId: string, updates: ProfileUpdate): Promise<UserProfile>
  deleteUser(userId: string): Promise<void>
  
  // Farmer-specific
  updateFarmDetails(userId: string, farmData: FarmDetails): Promise<FarmDetails>
  getFarmLocation(userId: string): Promise<Location>
  
  // Event Organizer-specific
  updateOrganizationDetails(userId: string, orgData: OrganizationDetails): Promise<OrganizationDetails>
}

interface UserRegistration {
  phoneNumber: string
  password: string
  role: "farmer" | "event_organizer" | "admin"
  name: string
  language: string
  farmDetails?: FarmDetails
  organizationDetails?: OrganizationDetails
}

interface FarmDetails {
  location: Location
  cropTypes: string[]
  farmSize: number
  storageCapacity: number
}

interface Location {
  latitude: number
  longitude: number
  address: string
  district: string
  state: string
}
```

### 2. Prediction Service

**Responsibilities:**
- Generate price predictions for crops and markets
- Calculate transport costs
- Compute profit analysis
- Generate selling strategy recommendations

**Interfaces:**

```typescript
interface PredictionService {
  // Price predictions
  getPricePredictions(request: PredictionRequest): Promise<PricePrediction[]>
  getHistoricalPrices(cropType: string, marketId: string, dateRange: DateRange): Promise<HistoricalPrice[]>
  
  // Transport costs
  calculateTransportCost(origin: Location, destination: Location, cropWeight: number): Promise<TransportCost>
  
  // Profit analysis
  calculateProfitAnalysis(farmerId: string, cropType: string, quantity: number): Promise<ProfitAnalysis[]>
  
  // Selling strategy
  generateSellingStrategy(farmerId: string, cropType: string, quantity: number, harvestDate: Date): Promise<SellingStrategy>
}

interface PredictionRequest {
  cropType: string
  farmLocation: Location
  quantity: number
  timeHorizon: number // days into future
  maxDistance: number // kilometers
}

interface PricePrediction {
  marketId: string
  marketName: string
  marketLocation: Location
  distance: number
  predictedPrice: number
  confidenceInterval: {
    lower: number
    upper: number
  }
  confidence: number // 0-1
  predictionDate: Date
  factors: PredictionFactors
}

interface PredictionFactors {
  historicalTrend: string
  seasonalDemand: string
  weatherImpact: string
  marketSupply: string
}

interface TransportCost {
  distance: number
  estimatedCost: number
  fuelCost: number
  vehicleType: string
  estimatedTime: number // minutes
  roadConditions: string
}

interface ProfitAnalysis {
  marketId: string
  marketName: string
  predictedRevenue: number
  transportCost: number
  harvestCost: number
  storageCost: number
  marketFees: number
  netProfit: number
  profitMargin: number
  riskLevel: "low" | "medium" | "high"
}

interface SellingStrategy {
  recommendedMarket: string
  recommendedDate: Date
  expectedProfit: number
  alternativeOptions: ProfitAnalysis[]
  reasoning: string
  weatherConsiderations: string[]
  riskFactors: string[]
}
```

### 3. Marketplace Service

**Responsibilities:**
- Manage crop requirements posted by event organizers
- Match farmers to relevant requirements
- Facilitate communication between parties
- Track fulfillment status

**Interfaces:**

```typescript
interface MarketplaceService {
  // Crop requirements
  createCropRequirement(organizerId: string, requirement: CropRequirementInput): Promise<CropRequirement>
  updateCropRequirement(requirementId: string, updates: CropRequirementUpdate): Promise<CropRequirement>
  cancelCropRequirement(requirementId: string): Promise<void>
  getCropRequirement(requirementId: string): Promise<CropRequirement>
  
  // Search and filter
  searchCropRequirements(filters: RequirementFilters): Promise<CropRequirement[]>
  getNearbyRequirements(location: Location, radius: number): Promise<CropRequirement[]>
  
  // Farmer interest
  expressInterest(farmerId: string, requirementId: string): Promise<Interest>
  getInterestedFarmers(requirementId: string): Promise<FarmerInterest[]>
  
  // Fulfillment
  markAsFulfilled(requirementId: string, farmerId: string): Promise<void>
  getFulfillmentHistory(userId: string): Promise<Fulfillment[]>
}

interface CropRequirementInput {
  cropType: string
  quantity: number
  unit: string
  qualitySpecs: string
  deliveryLocation: Location
  requiredDate: Date
  priceRange?: {
    min: number
    max: number
  }
  description: string
}

interface CropRequirement extends CropRequirementInput {
  id: string
  organizerId: string
  organizerName: string
  organizerContact: string
  status: "active" | "fulfilled" | "cancelled"
  createdAt: Date
  updatedAt: Date
  interestedFarmers: number
}

interface RequirementFilters {
  cropTypes?: string[]
  minQuantity?: number
  maxQuantity?: number
  dateRange?: DateRange
  maxDistance?: number
  location?: Location
}

interface FarmerInterest {
  farmerId: string
  farmerName: string
  farmerContact: string
  farmLocation: Location
  distance: number
  availableQuantity: number
  expressedAt: Date
}
```

### 4. Notification Service

**Responsibilities:**
- Send notifications via multiple channels (SMS, push, in-app)
- Manage notification preferences
- Track notification delivery status
- Queue and batch notifications for efficiency

**Interfaces:**

```typescript
interface NotificationService {
  // Send notifications
  sendNotification(notification: Notification): Promise<NotificationResult>
  sendBulkNotifications(notifications: Notification[]): Promise<NotificationResult[]>
  
  // Preferences
  updateNotificationPreferences(userId: string, preferences: NotificationPreferences): Promise<void>
  getNotificationPreferences(userId: string): Promise<NotificationPreferences>
  
  // History
  getNotificationHistory(userId: string, limit: number): Promise<Notification[]>
  markAsRead(notificationId: string): Promise<void>
}

interface Notification {
  userId: string
  type: "crop_requirement" | "price_alert" | "strategy_update" | "system"
  title: string
  message: string
  data?: any
  channels: ("sms" | "push" | "in_app")[]
  priority: "low" | "normal" | "high"
  language: string
}

interface NotificationPreferences {
  enableSMS: boolean
  enablePush: boolean
  enableInApp: boolean
  cropTypes: string[]
  maxDistance: number
  quietHours?: {
    start: string
    end: string
  }
}
```

### 5. Analytics Service

**Responsibilities:**
- Track prediction accuracy
- Generate user insights and reports
- Monitor system performance
- Provide admin dashboard data

**Interfaces:**

```typescript
interface AnalyticsService {
  // Farmer analytics
  getFarmerAnalytics(farmerId: string, dateRange: DateRange): Promise<FarmerAnalytics>
  getPredictionAccuracy(farmerId: string): Promise<AccuracyMetrics>
  
  // Admin analytics
  getSystemMetrics(dateRange: DateRange): Promise<SystemMetrics>
  getPredictionModelPerformance(): Promise<ModelPerformance[]>
  getUserActivityMetrics(): Promise<ActivityMetrics>
  
  // Reporting
  generateReport(reportType: string, parameters: any): Promise<Report>
}

interface FarmerAnalytics {
  totalSales: number
  averageProfit: number
  profitTrend: TimeSeries[]
  strategyFollowRate: number
  successfulStrategies: number
  bestMarkets: MarketStats[]
}

interface AccuracyMetrics {
  overallAccuracy: number
  cropAccuracy: Map<string, number>
  marketAccuracy: Map<string, number>
  recentPredictions: PredictionOutcome[]
}

interface SystemMetrics {
  activeFarmers: number
  activeOrganizers: number
  totalRequirements: number
  fulfilledRequirements: number
  averageResponseTime: number
  predictionAccuracy: number
  systemUptime: number
}
```

## Data Models

### User Models

```typescript
interface User {
  id: string
  phoneNumber: string
  passwordHash: string
  role: "farmer" | "event_organizer" | "admin"
  name: string
  language: string
  createdAt: Date
  lastLogin: Date
  isActive: boolean
}

interface Farmer extends User {
  farmDetails: FarmDetails
  notificationPreferences: NotificationPreferences
  verificationStatus: "pending" | "verified"
}

interface EventOrganizer extends User {
  organizationDetails: OrganizationDetails
  organizationType: "marriage" | "temple" | "event" | "other"
  verificationStatus: "pending" | "verified"
}
```

### Market Data Models

```typescript
interface Market {
  id: string
  name: string
  location: Location
  district: string
  state: string
  marketType: "mandi" | "wholesale" | "retail"
  operatingDays: string[]
  facilities: string[]
}

interface HistoricalPrice {
  id: string
  marketId: string
  cropType: string
  price: number
  unit: string
  date: Date
  volume: number
  source: string
}

interface WeatherData {
  location: Location
  date: Date
  temperature: {
    min: number
    max: number
  }
  rainfall: number
  humidity: number
  windSpeed: number
  forecast: WeatherForecast[]
}
```

### Transaction Models

```typescript
interface CropRequirement {
  id: string
  organizerId: string
  cropType: string
  quantity: number
  unit: string
  qualitySpecs: string
  deliveryLocation: Location
  requiredDate: Date
  priceRange?: PriceRange
  description: string
  status: "active" | "fulfilled" | "cancelled"
  createdAt: Date
  updatedAt: Date
}

interface Interest {
  id: string
  requirementId: string
  farmerId: string
  availableQuantity: number
  proposedPrice?: number
  message: string
  status: "pending" | "accepted" | "rejected"
  createdAt: Date
}

interface Fulfillment {
  id: string
  requirementId: string
  farmerId: string
  organizerId: string
  quantity: number
  agreedPrice: number
  deliveryDate: Date
  status: "agreed" | "delivered" | "completed"
  rating?: number
  feedback?: string
  createdAt: Date
  completedAt?: Date
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

