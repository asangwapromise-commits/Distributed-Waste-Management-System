# Viewport Endpoint and Cache Guide

## 1. Overview and Purpose
### What Is a Map Viewport?
### Why Load Only the Visible Map Area?

## 2. Prerequisites and Service Dependencies
### PostGIS Spatial Schema (Feature 21)
### Shared Map Color Palette (Feature 25)
### Redis Cache Service

## 3. Requesting Map Data for a Viewport
### Endpoint Path and HTTP Method
### Bounding-Box Query Parameters
### Example Request

## 4. Understanding the GeoJSON Response
### Waste Location Markers and Fill Colors
### Road Condition Segments and Line Styles
### Example Response

## 5. How Viewport Caching Works
### Redis Cache Lookup and Expiration
### ETag Headers and Cache Refresh (`If-None-Match`)

## 6. Spatial Indexing and Map Performance
### PostGIS Bounding-Box Filtering (`GiST` Index)
### Keeping Response Time Fast as Reports Grow

## 7. Validation Rules and Error Responses
### Invalid or Missing Bounding-Box Coordinates
### Common HTTP Status Codes

## 8. Verifying the Endpoint Locally
### Running the Map Service with Docker Compose
### Testing Requests with `curl`

## 9. Troubleshooting Common Issues
