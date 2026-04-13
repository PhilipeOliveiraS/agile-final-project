# Agile Project: Product Catalog Backlog & Governance

---

## 📋 User Story Template

---
name: User Story  
about: Template for creating Agile user stories  
title: "USER STORY: "  
labels: ""  
assignees: ""  
---

### 🧾 User Story
**As a** [type of user]  
**I need** [an action or feature]  
**So that** [a benefit or value is achieved]

---

### 🎯 Acceptance Criteria (Gherkin)

### Scenario 1
**Given** [initial context]  
**When** [action is performed]  
**Then** [expected result]  
**And** [additional outcome]

---

### 📊 Story Points
- Estimate: [1 | 2 | 3 | 5 | 8]

---

### 🏷️ Labels
- enhancement / technical debt

---

### ✅ Definition of Done
- [ ] Code implemented and reviewed  
- [ ] Unit tests created and passed  
- [ ] API endpoints validated  
- [ ] Deployment verified (if applicable)  
- [ ] Documentation updated  

---

# 🚀 User Stories

---

## 1. Create Product
**Labels:** enhancement  
**Story Points:** 3  

**As a** product manager  
**I need** to create a new product in the catalog  
**So that** new items can be made available for customers  

### Acceptance Criteria

**Scenario 1: Successful creation**  
Given valid product data  
When I send a POST request to /products  
Then the product should be stored in the database  
And a unique product ID should be generated  
And the API should return HTTP 201  

**Scenario 2: Invalid data**  
Given invalid or incomplete product data  
When I attempt to create the product  
Then the system should return HTTP 400  

---

## 2. Retrieve Product
**Labels:** enhancement  
**Story Points:** 2  

**As a** customer  
**I need** to retrieve a product  
**So that** I can view its details  

### Acceptance Criteria

**Scenario 1: Product found**  
Given a product exists  
When I send a GET request to /products/{id}  
Then the product data should be returned  
And the API should return HTTP 200  

**Scenario 2: Product not found**  
Given the product does not exist  
When I request the product  
Then the system should return HTTP 404  

---

## 3. Update Product
**Labels:** enhancement  
**Story Points:** 3  

**As a** product manager  
**I need** to update product information  
**So that** data remains accurate  

### Acceptance Criteria

**Scenario 1: Successful update**  
Given a product exists  
When I send a PUT request to /products/{id}  
Then the product should be updated  
And the API should return HTTP 200  

**Scenario 2: Invalid update**  
Given invalid update data  
When I attempt to update  
Then the system should return HTTP 400  

---

## 4. Delete Product
**Labels:** enhancement  
**Story Points:** 2  

**As a** product manager  
**I need** to delete a product  
**So that** obsolete products are removed  

### Acceptance Criteria

**Scenario 1: Successful deletion**  
Given a product exists  
When I send a DELETE request to /products/{id}  
Then the product should be removed  
And the API should return HTTP 204  

**Scenario 2: Product not found**  
Given the product does not exist  
When I attempt deletion  
Then the system should return HTTP 404  

---

## 5. Like Product
**Labels:** enhancement  
**Story Points:** 2  

**As a** customer  
**I need** to like a product  
**So that** I can express interest  

### Acceptance Criteria

**Scenario 1: Like product**  
Given a product exists  
When I send a POST request to /products/{id}/like  
Then the like count should increase  

**Scenario 2: Duplicate like**  
Given I already liked the product  
When I try to like again  
Then the system should prevent duplication  
And return HTTP 409  

---

## 6. Dislike Product
**Labels:** enhancement  
**Story Points:** 2  

**As a** customer  
**I need** to dislike a product  
**So that** I can express dissatisfaction  

### Acceptance Criteria

**Scenario 1: Dislike product**  
Given a product exists  
When I send a POST request to /products/{id}/dislike  
Then the dislike count should increase  

**Scenario 2: Duplicate dislike**  
Given I already disliked the product  
When I try again  
Then the system should prevent duplication  
And return HTTP 409  

---

## 7. List All Products (ICEBOX)
**Labels:** enhancement  
**Story Points:** 3  

**As a** customer  
**I need** to list all products  
**So that** I can browse the catalog  

### Acceptance Criteria

**Scenario 1: Products available**  
Given products exist  
When I send a GET request to /products  
Then all products should be returned  
And the API should return HTTP 200  

**Scenario 2: No products**  
Given no products exist  
When I request the list  
Then an empty list should be returned  

---

## 8. Query Products (ICEBOX)
**Labels:** enhancement  
**Story Points:** 3  

**As a** customer  
**I need** to filter products  
**So that** I can find specific items  

### Acceptance Criteria

**Scenario 1: Matching results**  
Given products exist  
When I send a GET request with filters  
Then matching products should be returned  

**Scenario 2: No results**  
Given no matching products  
When I apply filters  
Then an empty result should be returned  

---

## 9. Cloud Hosting (TECHNICAL DEBT)
**Labels:** technical debt  
**Story Points:** 5  

**As a** DevOps engineer  
**I need** to deploy the application to the cloud  
**So that** it is scalable and available  

### Acceptance Criteria

**Scenario 1: Deployment success**  
Given the application is ready  
When deployed to cloud infrastructure  
Then it should be accessible via HTTPS  
And uptime should be at least 99.9%  

---

## 10. CI/CD Automation (TECHNICAL DEBT)
**Labels:** technical debt  
**Story Points:** 5  

**As a** DevOps engineer  
**I need** automated pipelines  
**So that** deployments are fast and reliable  

### Acceptance Criteria

**Scenario 1: Successful pipeline**  
Given code is pushed to repository  
When the CI/CD pipeline runs  
Then tests should execute automatically  
And deployment should be triggered  

**Scenario 2: Pipeline failure**  
Given a failure occurs  
When pipeline execution fails  
Then the system should notify the team  

---

# 🧠 Governance

## Kanban Organization
- Product Backlog: 1–6, 9, 10  
- Icebox: 7, 8  

## Sprint 1 (Top 4 Stories)
- Create Product  
- Retrieve Product  
- Update Product  
- Delete Product  

---

# 👨‍💻 Professional Vision

This project demonstrates the application of Agile, Scrum, and DevOps practices in designing a scalable product catalog service.  
It reflects a commitment to building reliable, automated, and cloud-native systems aligned with modern platform engineering principles.

---