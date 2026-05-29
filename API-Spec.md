# Jam Find API Documentation
> Note: This document was created with the help of AI and based off of the following example: https://beeceptor.com/docs/concepts/openapi-sample-spec/

## Overview
A social music platform API for connecting musicians and finding jam sessions. This API allows users to create profiles with instruments and genres, discover other musicians, post about jam sessions or band openings, like posts, and communicate through messages and conversations.

All endpoints require authentication via Firebase tokens passed as Bearer tokens.

---

## OpenAPI Specification

```yaml
openapi: 3.1.0
info:
  title: Jam Find API
  description: "A social music platform API for connecting musicians and finding jam sessions. This API allows users
                to create profiles with instruments and genres, discover other musicians, post about jam sessions or
                band openings, like posts, and communicate through messages and conversations. All endpoints require
                authentication via Firebase tokens passed as Bearer tokens."
  version: 1.0.0
  contact:
    name: Raul Preciado @raulp93 and Joseph Sepe @sepej-osu
    name: TBD

servers:
  - url: http://localhost:8000/api/v1
    description: Local development environment
  - url: https://api.jamfind.com/api/v1
    description: Production environment

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: Firebase authentication token

  schemas:
    # Enum Schemas
    Gender:
      type: string
      enum:
        - prefer_not_to_say
        - male
        - female
        - non_binary
        - not_listed
      description: User's gender identity

    PostType:
      type: string
      enum:
        - looking_for_band
        - looking_for_musicians
        - looking_to_jam
        - sharing_music
      description: Type of post content

    InstrumentType:
      type: string
      enum:
        - electric_guitar
        - acoustic_guitar
        - electric_bass
        - drums
        - piano
        - keyboard
        - vocals
        - dj_production
        - trumpet
        - saxophone
        - other
      description: Musical instruments available

    GenreType:
      type: string
      enum:
        - rock
        - pop
        - jazz
        - blues
        - country
        - r_n_b
        - hip_hop
        - hardcore
        - electronic
        - classical
        - metal
        - death_metal
        - folk
        - reggae
        - punk
        - indie
        - soul
        - funk
        - latin
        - alternative
        - gospel
        - experimental
        - other
      description: Music genres

    # Location Schema
    Location:
      type: object
      properties:
        placeId:
          type: string
          description: Google Place ID for the location
          example: "ChIJIQBpAG2dQIcR_Ust8ZftJZQ"
        formattedAddress:
          type: string
          description: Formatted address of the location
          example: "New York, NY 10001, USA"
        lat:
          type: number
          format: double
          description: Latitude coordinate
          example: 40.7128
        lng:
          type: number
          format: double
          description: Longitude coordinate
          example: -74.0060
        geohash:
          type: string
          description: Geohash for efficient geographic querying
          example: "dr5regw"
        zipCode:
          type: string
          description: Postal/ZIP code of the location
          example: "10001"
      additionalProperties: false

    # Instrument Schema
    Instrument:
      type: object
      required:
        - name
        - skillLevel
      properties:
        name:
          type: string
          description: Name of the musical instrument
          example: "electric_guitar"
        skillLevel:
          type: integer
          minimum: 1
          maximum: 5
          description: Skill level from 1 (beginner) to 5 (expert)
          example: 4
      additionalProperties: false
      example:
        name: "electric_guitar"
        skillLevel: 4

    # Profile Schemas
    ProfileCreate:
      type: object
      required:
        - userId
        - email
        - firstName
        - lastName
      properties:
        userId:
          type: string
          description: Firebase Authentication UID
          example: "user_123abc"
        email:
          type: string
          format: email
          description: User's email address
          example: "john.doe@example.com"
        firstName:
          type: string
          description: User's first name
          example: "John"
        lastName:
          type: string
          description: User's last name
          example: "Doe"
        birthDate:
          type: string
          format: date-time
          description: User's date of birth
          example: "1995-05-15T00:00:00Z"
        gender:
          $ref: '#/components/schemas/Gender'
        bio:
          type: string
          maxLength: 500
          description: User's biography or profile description
          example: "Passionate guitarist looking to jam with other musicians!"
        experienceYears:
          type: integer
          minimum: 0
          description: Years of musical experience
          example: 8
        profilePicUrl:
          type: string
          format: uri
          description: URL to user's profile picture
          example: "https://example.com/profiles/user_123abc.jpg"
        location:
          $ref: '#/components/schemas/Location'
        instruments:
          type: array
          items:
            $ref: '#/components/schemas/Instrument'
          description: List of instruments the user plays
          example:
            - name: "electric_guitar"
              skillLevel: 4
            - name: "vocals"
              skillLevel: 3
        genres:
          type: array
          items:
            type: string
          description: List of preferred music genres
          example: ["rock", "blues", "indie"]
      additionalProperties: false

    ProfileResponse:
      type: object
      required:
        - userId
        - email
        - firstName
        - lastName
        - createdAt
        - updatedAt
      properties:
        userId:
          type: string
          description: Firebase UID
          example: "user_123abc"
        email:
          type: string
          format: email
          description: Email address
          example: "john.doe@example.com"
        firstName:
          type: string
          description: First name
          example: "John"
        lastName:
          type: string
          description: Last name
          example: "Doe"
        bio:
          type: string
          maxLength: 500
          nullable: true
          description: Biography
          example: "Passionate guitarist looking to jam with other musicians!"
        experienceYears:
          type: integer
          minimum: 0
          nullable: true
          description: Years of experience
          example: 8
        profilePicUrl:
          type: string
          format: uri
          nullable: true
          description: Profile picture URL
          example: "https://example.com/profiles/user_123abc.jpg"
        location:
          $ref: '#/components/schemas/Location'
          nullable: true
        instruments:
          type: array
          items:
            $ref: '#/components/schemas/Instrument'
          description: List of instruments
          example:
            - name: "electric_guitar"
              skillLevel: 4
            - name: "vocals"
              skillLevel: 3
        genres:
          type: array
          items:
            type: string
          description: List of genres
          example: ["rock", "blues", "indie"]
        createdAt:
          type: string
          format: date-time
          description: Profile creation timestamp
          example: "2024-01-15T10:30:00Z"
        updatedAt:
          type: string
          format: date-time
          description: Profile last update timestamp
          example: "2024-03-08T14:22:45Z"
        averageRating:
          type: number
          format: float
          minimum: 0
          maximum: 5
          nullable: true
          description: Average star rating from user reviews
          example: 4.2
        reviewCount:
          type: integer
          minimum: 0
          nullable: true
          description: Total number of reviews received
          example: 12
      additionalProperties: false

    # Post Schemas
    PostCreate:
      type: object
      required:
        - title
        - body
        - postType
      properties:
        title:
          type: string
          maxLength: 100
          description: Post title
          example: "Looking for Blues Jam Partners in NYC"
        body:
          type: string
          maxLength: 1000
          description: Post content
          example: "I'm a guitarist with 5 years of experience looking for musicians to jam with on weekends. Interested in blues and rock genres."
        postType:
          $ref: '#/components/schemas/PostType'
        location:
          $ref: '#/components/schemas/Location'
          nullable: true
        instruments:
          type: array
          items:
            $ref: '#/components/schemas/Instrument'
          description: Associated instruments
          example:
            - name: "electric_guitar"
              skillLevel: 4
        genres:
          type: array
          items:
            type: string
          description: Associated genres
          example: ["blues", "rock"]
        photoUrl:
          type: string
          format: uri
          nullable: true
          description: URL to the post's photo in Firebase Storage
          example: "https://storage.googleapis.com/.../photo.jpg"
        photoThumbUrl:
          type: string
          format: uri
          nullable: true
          description: URL to the generated photo thumbnail
          example: "https://storage.googleapis.com/.../photo_thumb.jpg"
        songUrl:
          type: string
          format: uri
          nullable: true
          description: URL to the post's audio sample in Firebase Storage
          example: "https://storage.googleapis.com/.../sample.mp3"
      additionalProperties: false

    PostResponse:
      type: object
      required:
        - postId
        - userId
        - firstName
        - lastName
        - title
        - body
        - postType
        - likes
        - likedByCurrentUser
        - edited
        - createdAt
        - updatedAt
      properties:
        postId:
          type: string
          description: Unique post identifier
          example: "post_456def"
        userId:
          type: string
          description: Creator's Firebase UID
          example: "user_123abc"
        firstName:
          type: string
          description: Creator's first name
          example: "John"
        lastName:
          type: string
          description: Creator's last name
          example: "Doe"
        title:
          type: string
          maxLength: 100
          description: Post title
          example: "Looking for Blues Jam Partners in NYC"
        body:
          type: string
          maxLength: 1000
          description: Post content
          example: "I'm a guitarist with 5 years of experience looking for musicians to jam with on weekends. Interested in blues and rock genres."
        postType:
          $ref: '#/components/schemas/PostType'
        profilePicUrl:
          type: string
          format: uri
          nullable: true
          description: Creator's profile picture URL
          example: "https://example.com/profiles/user_123abc.jpg"
        location:
          $ref: '#/components/schemas/Location'
          nullable: true
        instruments:
          type: array
          items:
            $ref: '#/components/schemas/Instrument'
          example:
            - name: "electric_guitar"
              skillLevel: 4
        genres:
          type: array
          items:
            type: string
          example: ["blues", "rock"]
        photoUrl:
          type: string
          format: uri
          nullable: true
          description: URL to the post's photo
          example: "https://storage.googleapis.com/.../photo.jpg"
        photoThumbUrl:
          type: string
          format: uri
          nullable: true
          description: URL to the generated photo thumbnail
          example: "https://storage.googleapis.com/.../photo_thumb.jpg"
        songUrl:
          type: string
          format: uri
          nullable: true
          description: URL to the post's audio sample
          example: "https://storage.googleapis.com/.../sample.mp3"
        likes:
          type: integer
          minimum: 0
          description: Total number of likes on the post
          example: 5
        likedByCurrentUser:
          type: boolean
          description: Whether the current user has liked this post
          example: true
        edited:
          type: boolean
          description: Whether the post has been edited after creation
          example: false
        createdAt:
          type: string
          format: date-time
          description: Post creation timestamp
          example: "2024-03-05T12:00:00Z"
        updatedAt:
          type: string
          format: date-time
          description: Post last update timestamp
          example: "2024-03-05T12:00:00Z"
      additionalProperties: false

    # Like Response
    LikeResponse:
      type: object
      required:
        - postId
        - likes
        - liked
        - message
      properties:
        postId:
          type: string
          description: ID of the liked/unliked post
          example: "post_456def"
        likes:
          type: integer
          minimum: 0
          description: Updated total likes on the post
          example: 6
        liked:
          type: boolean
          description: Whether the post is now liked by the current user
          example: true
        message:
          type: string
          description: Operation result message
          example: "Post liked successfully"
      additionalProperties: false

    # Conversation Schemas
    ConversationCreate:
      type: object
      required:
        - participantIds
      properties:
        participantIds:
          type: array
          items:
            type: string
          description: Array of user IDs to include in the conversation
          example: ["user_123abc", "user_789xyz"]
      additionalProperties: false

    ConversationResponse:
      type: object
      required:
        - conversationId
        - participantIds
        - lastMessage
        - lastMessageTime
        - createdAt
      properties:
        conversationId:
          type: string
          description: Unique conversation identifier
          example: "conv_abc123"
        participantIds:
          type: array
          items:
            type: string
          description: Array of participant user IDs
          example: ["user_123abc", "user_789xyz"]
        lastMessage:
          type: string
          nullable: true
          description: Preview of the last message
          example: "Yeah, let's jam this Saturday!"
        lastMessageTime:
          type: string
          format: date-time
          nullable: true
          description: Timestamp of the last message
          example: "2024-03-08T09:45:00Z"
        createdAt:
          type: string
          format: date-time
          description: Conversation creation timestamp
          example: "2024-03-01T14:30:00Z"
      additionalProperties: false

    # Message Schemas
    MessageCreate:
      type: object
      required:
        - text
      properties:
        text:
          type: string
          description: Message content
          example: "Hey! Are you available to jam next weekend?"
      additionalProperties: false

    MessageResponse:
      type: object
      required:
        - messageId
        - conversationId
        - senderId
        - text
        - createdAt
      properties:
        messageId:
          type: string
          description: Unique message identifier
          example: "msg_xyz789"
        conversationId:
          type: string
          description: Conversation ID this message belongs to
          example: "conv_abc123"
        senderId:
          type: string
          description: Sender's user ID
          example: "user_123abc"
        text:
          type: string
          description: Message content
          example: "Hey! Are you available to jam next weekend?"
        createdAt:
          type: string
          format: date-time
          description: Message creation timestamp
          example: "2024-03-08T09:30:00Z"
      additionalProperties: false

    # Review Schemas
    ReviewCreate:
      type: object
      required:
        - rating
      properties:
        rating:
          type: integer
          minimum: 1
          maximum: 5
          description: Star rating from 1 (lowest) to 5 (highest)
          example: 4
        text:
          type: string
          maxLength: 1000
          nullable: true
          description: Optional text review
          example: "Great musician, very easy to collaborate with!"
      additionalProperties: false

    ReviewResponse:
      type: object
      required:
        - reviewId
        - reviewerId
        - reviewerFirstName
        - reviewerLastName
        - rating
        - createdAt
      properties:
        reviewId:
          type: string
          description: Unique review identifier
          example: "review_abc123"
        reviewerId:
          type: string
          description: Firebase UID of the reviewer
          example: "user_789xyz"
        reviewerFirstName:
          type: string
          description: Reviewer's first name
          example: "Jane"
        reviewerLastName:
          type: string
          description: Reviewer's last name
          example: "Smith"
        reviewerProfilePicUrl:
          type: string
          format: uri
          nullable: true
          description: Reviewer's profile picture URL
          example: "https://example.com/profiles/user_789xyz.jpg"
        rating:
          type: integer
          minimum: 1
          maximum: 5
          description: Star rating
          example: 4
        text:
          type: string
          nullable: true
          description: Review text
          example: "Great musician, very easy to collaborate with!"
        createdAt:
          type: string
          format: date-time
          description: Review creation timestamp
          example: "2024-03-10T09:00:00Z"
      additionalProperties: false

    PaginatedReviewsResponse:
      type: object
      properties:
        reviews:
          type: array
          items:
            $ref: '#/components/schemas/ReviewResponse'
        nextPageToken:
          type: string
          nullable: true
          description: Token for fetching the next page
      additionalProperties: false

    # Error Responses
    Error400:
      type: object
      properties:
        detail:
          type: string
          description: Error description

    Error401:
      type: object
      properties:
        detail:
          type: string
          description: Authentication failed

    Error404:
      type: object
      properties:
        detail:
          type: string
          description: Resource not found

    Error409:
      type: object
      properties:
        detail:
          type: string
          description: Conflict (e.g., duplicate resource)

    Error500:
      type: object
      properties:
        detail:
          type: string
          description: Internal server error

security:
  - BearerAuth: []

paths:
  /profiles:
    post:
      summary: Create a new user profile
      description: Create a new profile for the authenticated user. Users can only create their own profile.
      tags:
        - Profiles
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProfileCreate'
            example:
              userId: "user_123abc"
              email: "john.doe@example.com"
              firstName: "John"
              lastName: "Doe"
              gender: "male"
              bio: "Passionate guitarist looking to jam with other musicians!"
              experienceYears: 8
              profilePicUrl: "https://example.com/profiles/user_123abc.jpg"
              instruments:
                - name: "electric_guitar"
                  skillLevel: 4
                - name: "vocals"
                  skillLevel: 3
              genres: ["rock", "blues", "indie"]
      responses:
        '201':
          description: Profile created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProfileResponse'
              example:
                userId: "user_123abc"
                email: "john.doe@example.com"
                firstName: "John"
                lastName: "Doe"
                gender: "male"
                bio: "Passionate guitarist looking to jam with other musicians!"
                experienceYears: 8
                profilePicUrl: "https://example.com/profiles/user_123abc.jpg"
                instruments:
                  - name: "electric_guitar"
                    skillLevel: 4
                  - name: "vocals"
                    skillLevel: 3
                genres: ["rock", "blues", "indie"]
                createdAt: "2024-03-08T10:15:00Z"
                updatedAt: "2024-03-08T10:15:00Z"
        '400':
          description: Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized - missing or invalid authentication
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '409':
          description: Profile already exists or email already registered
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error409'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /profiles/{userId}:
    get:
      summary: Get a user profile
      description: Retrieve the profile of a specific user by their user ID
      tags:
        - Profiles
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
          description: Firebase UID of the user
      responses:
        '200':
          description: Profile retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProfileResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Profile not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    patch:
      summary: Update a user profile
      description: Update the profile of the authenticated user. Users can only update their own profile.
      tags:
        - Profiles
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
          description: Firebase UID of the user to update
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ProfileUpdate'
      responses:
        '200':
          description: Profile updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProfileResponse'
        '400':
          description: Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Profile not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '409':
          description: Email already taken
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error409'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    delete:
      summary: Delete a user account
      description: Permanently delete the authenticated user's account. Cascades to mark the user's reviews as "Deleted User", delete reviews left against the user, and remove their media from Firebase Storage.
      tags:
        - Profiles
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
          description: Firebase UID of the user to delete
      responses:
        '204':
          description: Account deleted successfully
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Profile not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /profiles/{userId}/reviews:
    get:
      summary: List reviews for a user
      description: Retrieve a paginated list of reviews for a given user profile.
      tags:
        - Reviews
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
          description: Firebase UID of the reviewed user
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            default: 10
          description: Maximum number of reviews to return
        - name: last_doc_id
          in: query
          schema:
            type: string
          description: Document ID for pagination
      responses:
        '200':
          description: Reviews retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaginatedReviewsResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: User not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    post:
      summary: Create a review for a user
      description: Submit a star rating and optional text review for another user. Users cannot review themselves or submit duplicate reviews.
      tags:
        - Reviews
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
          description: Firebase UID of the user being reviewed
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ReviewCreate'
            example:
              rating: 4
              text: "Great musician, very easy to collaborate with!"
      responses:
        '201':
          description: Review created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ReviewResponse'
        '400':
          description: Invalid input or self-review attempt
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: User not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '409':
          description: Reviewer has already submitted a review for this user
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error409'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /profiles/{userId}/reviews/{reviewId}:
    get:
      summary: Get a single review
      description: Retrieve a specific review by its ID.
      tags:
        - Reviews
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
          description: Firebase UID of the reviewed user
        - name: reviewId
          in: path
          required: true
          schema:
            type: string
          description: Unique review identifier
      responses:
        '200':
          description: Review retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ReviewResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Review not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    delete:
      summary: Delete a review
      description: Delete a review. Only the original reviewer can delete their own review.
      tags:
        - Reviews
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: string
          description: Firebase UID of the reviewed user
        - name: reviewId
          in: path
          required: true
          schema:
            type: string
          description: Unique review identifier
      responses:
        '204':
          description: Review deleted successfully
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Review not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /posts:
    post:
      summary: Create a new post
      description: Create a new post. The post will be attributed to the authenticated user.
      tags:
        - Posts
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PostCreate'
            example:
              title: "Looking for Blues Jam Partners in NYC"
              body: "I'm a guitarist with 5 years of experience looking for musicians to jam with on weekends. Interested in blues and rock genres."
              postType: "looking_to_jam"
              instruments:
                - name: "electric_guitar"
                  skillLevel: 4
              genres: ["blues", "rock"]
      responses:
        '201':
          description: Post created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PostResponse'
              example:
                postId: "post_456def"
                userId: "user_123abc"
                firstName: "John"
                lastName: "Doe"
                title: "Looking for Blues Jam Partners in NYC"
                body: "I'm a guitarist with 5 years of experience looking for musicians to jam with on weekends. Interested in blues and rock genres."
                postType: "looking_to_jam"
                profilePicUrl: "https://example.com/profiles/user_123abc.jpg"
                instruments:
                  - name: "electric_guitar"
                    skillLevel: 4
                genres: ["blues", "rock"]
                likes: 0
                likedByCurrentUser: false
                edited: false
                createdAt: "2024-03-08T11:20:00Z"
                updatedAt: "2024-03-08T11:20:00Z"
        '400':
          description: Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    get:
      summary: List posts
      description: Retrieve a paginated list of posts with optional filters
      tags:
        - Posts
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            default: 10
          description: Maximum number of posts to return
        - name: last_doc_id
          in: query
          schema:
            type: string
          description: Document ID for pagination (from previous response)
        - name: post_type
          in: query
          schema:
            $ref: '#/components/schemas/PostType'
          description: Filter posts by type
      responses:
        '200':
          description: List of posts retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaginatedPostsResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /posts/{postId}:
    get:
      summary: Get a single post
      description: Retrieve details of a specific post by its ID
      tags:
        - Posts
      parameters:
        - name: postId
          in: path
          required: true
          schema:
            type: string
          description: Unique post identifier
          example: "post_456def"
      responses:
        '200':
          description: Post retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PostResponse'
              example:
                postId: "post_456def"
                userId: "user_123abc"
                firstName: "John"
                lastName: "Doe"
                title: "Looking for Blues Jam Partners in NYC"
                body: "I'm a guitarist with 5 years of experience looking for musicians to jam with on weekends."
                postType: "looking_to_jam"
                profilePicUrl: "https://example.com/profiles/user_123abc.jpg"
                instruments:
                  - name: "electric_guitar"
                    skillLevel: 4
                genres: ["blues", "rock"]
                likes: 5
                likedByCurrentUser: true
                edited: false
                createdAt: "2024-03-05T12:00:00Z"
                updatedAt: "2024-03-05T12:00:00Z"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Post not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    patch:
      summary: Update a post
      description: Update a post. Only the post creator can update their own posts.
      tags:
        - Posts
      parameters:
        - name: postId
          in: path
          required: true
          schema:
            type: string
          description: Unique post identifier
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PostUpdate'
      responses:
        '200':
          description: Post updated successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PostResponse'
        '400':
          description: Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Post not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    delete:
      summary: Delete a post
      description: Delete a post. Only the post creator can delete their own posts.
      tags:
        - Posts
      parameters:
        - name: postId
          in: path
          required: true
          schema:
            type: string
          description: Unique post identifier
      responses:
        '204':
          description: Post deleted successfully
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Post not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /posts/{postId}/like:
    post:
      summary: Toggle like on a post
      description: Like or unlike a post. If the user hasn't liked the post, it adds a like. If already liked, it removes the like.
      tags:
        - Likes
      parameters:
        - name: postId
          in: path
          required: true
          schema:
            type: string
          description: Unique post identifier
          example: "post_456def"
      responses:
        '200':
          description: Like toggled successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LikeResponse'
              example:
                postId: "post_456def"
                likes: 6
                liked: true
                message: "Post liked successfully"
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Post not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /location/resolve/{zipCode}:
    get:
      summary: Resolve ZIP code to location
      description: Resolve a ZIP code to a full Location object with coordinates and geohash. This endpoint checks the cache first, then queries Google Maps API if necessary.
      tags:
        - Location
      parameters:
        - name: zipCode
          in: path
          required: true
          schema:
            type: string
          description: ZIP/postal code to resolve
      responses:
        '200':
          description: Location resolved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Location'
        '400':
          description: Invalid ZIP code format
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Could not resolve location for the given ZIP code
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '503':
          description: Database error while accessing location cache
          content:
            application/json:
              schema:
                type: object
                properties:
                  detail:
                    type: string
        '500':
          description: Unexpected server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /conversations:
    post:
      summary: Create a new conversation
      description: Create a new conversation between multiple users
      tags:
        - Conversations
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ConversationCreate'
            example:
              participantIds: ["user_123abc", "user_789xyz"]
      responses:
        '201':
          description: Conversation created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ConversationResponse'
              example:
                conversationId: "conv_abc123"
                participantIds: ["user_123abc", "user_789xyz"]
                lastMessage: null
                lastMessageTime: null
                createdAt: "2024-03-08T14:00:00Z"
        '400':
          description: Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    get:
      summary: List conversations for current user
      description: Retrieve a paginated list of conversations for the authenticated user
      tags:
        - Conversations
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            default: 10
          description: Maximum number of conversations to return
        - name: last_doc_id
          in: query
          schema:
            type: string
          description: Document ID for pagination
      responses:
        '200':
          description: Conversations retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaginatedConversationsResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /conversations/{conversationId}:
    get:
      summary: Get a conversation
      description: Retrieve details of a specific conversation
      tags:
        - Conversations
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
          description: Unique conversation identifier
      responses:
        '200':
          description: Conversation retrieved successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ConversationResponse'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Conversation not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    delete:
      summary: Delete a conversation
      description: Delete a conversation and all its associated messages. Only active participants can delete a conversation.
      tags:
        - Conversations
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
          description: Unique conversation identifier
      responses:
        '204':
          description: Conversation deleted successfully
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '403':
          description: Forbidden — user is not a participant in this conversation
          content:
            application/json:
              schema:
                type: object
                properties:
                  detail:
                    type: string
        '404':
          description: Conversation not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

  /conversations/{conversationId}/messages:
    post:
      summary: Send a message
      description: Send a message in a conversation
      tags:
        - Messages
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
          description: Unique conversation identifier
          example: "conv_abc123"
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/MessageCreate'
            example:
              text: "Hey! Are you available to jam this Saturday?"
      responses:
        '201':
          description: Message sent successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/MessageResponse'
              example:
                messageId: "msg_xyz789"
                conversationId: "conv_abc123"
                senderId: "user_123abc"
                text: "Hey! Are you available to jam this Saturday?"
                createdAt: "2024-03-08T14:05:00Z"
        '400':
          description: Invalid input
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error400'
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Conversation not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

    get:
      summary: List messages in a conversation
      description: Retrieve a paginated list of messages from a conversation
      tags:
        - Messages
      parameters:
        - name: conversationId
          in: path
          required: true
          schema:
            type: string
          description: Unique conversation identifier
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            default: 20
          description: Maximum number of messages to return
        - name: last_doc_id
          in: query
          schema:
            type: string
          description: Document ID for pagination
      responses:
        '200':
          description: Messages retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  messages:
                    type: array
                    items:
                      $ref: '#/components/schemas/MessageResponse'
                  nextPageToken:
                    type: string
                    nullable: true
        '401':
          description: Unauthorized
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error401'
        '404':
          description: Conversation not found
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error404'
        '500':
          description: Server error
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error500'

tags:
  - name: Profiles
    description: User profile management endpoints
  - name: Posts
    description: Post creation, retrieval, and management endpoints
  - name: Likes
    description: Post like/unlike endpoints
  - name: Location
    description: Location resolution and utility endpoints
  - name: Conversations
    description: Conversation and messaging endpoints
  - name: Messages
    description: Message endpoints within conversations
  - name: Reviews
    description: User review and rating endpoints
```

---

## Base URL

- **Local Development:** `http://localhost:8000/api/v1`
- **Production:** `https://api.jamfind.com/api/v1`

## Authentication

All endpoints require Bearer token authentication using Firebase tokens. Include the token in the Authorization header:

```
Authorization: Bearer <firebase_token>
```

## Resources

- **Profiles** - User profile management
- **Posts** - Post creation and management
- **Likes** - Post engagement
- **Location** - Geographic utilities
- **Conversations** - Direct messaging
- **Messages** - Message content

