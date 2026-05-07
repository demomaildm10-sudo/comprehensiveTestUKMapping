# Spring Boot Tests Documentation

## Overview

Testing plays an important role in this Spring Boot infrastructure prediction project by helping maintain reliable data processing, accurate geospatial calculations, and stable network hierarchy generation.

The test suite is built using:

- Spring Boot testing support with `@SpringBootTest`
- `@Transactional` annotations for isolated test execution
- `JdbcTemplate` for direct database verification
- JUnit 5 (Jupiter) for assertions and test execution
- PostGIS spatial functions for geometry-related operations

The tests cover both:

- Repository-level functionality (database operations)
- Service-level workflows (business logic and orchestration)

### Simple Explanation

This project uses automated tests to make sure the system works correctly before changes are released.

The tests check things like:

- Whether the database works properly
- Whether network points connect correctly
- Whether the application starts without errors
- Whether the prediction workflow runs in the correct order

Different tools are used to test different parts of the application.

For example:

- `JUnit` is used to check expected results
- `JdbcTemplate` directly checks database data
- `PostGIS` helps test map and location calculations

---

# OsmToKuwaibaApplicationTests

## Purpose

Ensures the Spring Boot application starts successfully and the application context loads without issues.

### Simple Explanation

This is the most basic test in the project.

It simply checks:

> “Can the application start properly without crashing?”

If this test fails, it usually means there is a configuration or dependency problem.

---

## What is being tested

### `contextLoads()`

- Confirms that the Spring Boot application context initializes correctly
- Acts as a basic smoke test for application startup

### Simple Explanation

The `contextLoads()` test checks whether Spring Boot can create all required components (`beans`) during startup.

Think of it like:

> Turning on a car engine just to see whether the car starts.

It does not test business logic.  
It only confirms the application can boot successfully.

---

## Why these tests matter

Context loading tests help verify that the application configuration is valid before more advanced tests are executed.

They help identify issues such as:

- Missing bean definitions
- Circular dependencies
- Incorrect configuration properties
- Startup failures caused by invalid wiring

### Simple Explanation

This test catches major setup problems early.

Examples:

- A required service was not created
- Two classes depend on each other incorrectly
- Database settings are wrong
- A configuration file has missing values

Without this test, the whole application may fail before other tests even run.

---

## Improvements

- The current test is lightweight but effective for startup validation
- Additional checks could verify important bean initialization such as database connectivity

### Simple Explanation

The test is good for basic startup checking, but it could be improved by also verifying:

- Database connection works
- Important services are available
- Required configuration values are loaded correctly

---

# BuildingDropPointTests

## Purpose

Tests the `BuildingDropPointRepository` and validates clustering logic between buildings and network poles.

### Simple Explanation

This test checks how buildings are grouped together and connected to nearby poles.

The system tries to determine:

> “Which buildings should connect to which pole?”

This is important for building the network topology correctly.

---

## What is being tested

### `insertPoleClusters()`

- Verifies that poles are generated for grouped buildings
- Ensures only valid pole records are created

### Simple Explanation

This test checks whether the system correctly creates poles for groups of nearby buildings.

If buildings are close together, they should share a pole.

---

### `insertPoleClusters_doesNotCreatePolesWhenNoBuildingsExist()`

- Verifies the system handles empty datasets correctly

### Simple Explanation

This test checks whether the system behaves safely when there are no buildings.

The application should not crash or create invalid data.

---

### `updateBuildingParents()`

- Ensures every building receives a parent pole assignment

### Simple Explanation

Each building should know which pole it belongs to.

This test confirms that every building gets connected correctly.

---

### `updateBuildingParents_bdpParentIdLinksToPole()`

- Validates that assigned parent IDs reference existing pole records

### Simple Explanation

This makes sure buildings are connected to real poles that actually exist in the database.

It prevents broken relationships.

---

## Why these tests matter

Building-to-pole relationships are a key part of the network prediction process.

Incorrect clustering or parent assignments could lead to:

- Broken network paths
- Unreachable buildings
- Invalid topology generation

### Simple Explanation

If buildings connect to the wrong poles, the whole network design becomes inaccurate.

That could cause:

- Wrong routing predictions
- Buildings becoming disconnected
- Invalid infrastructure planning

---

# LinkedBuildingRepositoryTests

## Purpose

Tests the `LinkedBuildingRepository` and validates UPRN linking operations and building retrieval functionality.

### Simple Explanation

This test checks whether buildings are correctly linked to official UK property records using UPRNs.

A UPRN is like a unique ID for a property.

---

## What is being tested

### `findAll()`

- Retrieves all linked building records from the database

### Simple Explanation

Checks whether all linked building records can be loaded correctly.

---

### `findByUprn()`

- Searches for buildings using a UPRN identifier

### Simple Explanation

Checks whether a building can be found using its official property ID.

---

### `findByUprn_returnsEmptyListWhenUprnDoesNotExist()`

- Ensures non-existent UPRNs are handled gracefully

### Simple Explanation

If someone searches for a building that does not exist, the system should safely return nothing instead of crashing.

---

## Why these tests matter

UPRN linking connects OpenStreetMap building data with official UK addressing records.

Correct associations are important for:

- Accurate delivery predictions
- Address verification
- Reliable infrastructure mapping

### Simple Explanation

Correct UPRN linking improves the accuracy of the system.

It helps the application understand:

- Real building addresses
- Official property data
- Correct service locations

---

# NetworkConnectionTests

## Purpose

Tests the `NetworkConnectionRepository` and validates infrastructure connection generation.

### Simple Explanation

This test checks whether different network devices are connected correctly.

For example:

- Buildings → Poles
- Poles → Cabinets
- Cabinets → Aggregators

---

## What is being tested

### `insertDropConnections()`

- Creates connections between buildings and poles

### Simple Explanation

Checks whether buildings are connected to poles correctly.

---

### `insertFeederConnections()`

- Creates pole-to-cabinet connections

### Simple Explanation

Checks whether poles connect to cabinets properly.

---

### `insertDistributionConnections()`

- Creates cabinet-to-aggregator connections

### Simple Explanation

Checks whether cabinets connect to higher-level network devices.

---

## Why these tests matter

Network connections define the routing structure of the infrastructure model.

Without valid connections:

- Signal paths cannot be traced
- Infrastructure mapping becomes unreliable
- Prediction accuracy decreases

### Simple Explanation

These connections create the path that signals travel through.

If connections are wrong:

- Network paths break
- Routing becomes incorrect
- Predictions become unreliable

---

# NetworkPointTests

## Purpose

Tests the `NetworkPointRepository` and validates hierarchical network node creation and management.

### Simple Explanation

This test checks whether the system creates and manages network points correctly.

Examples of network points:

- Poles
- Cabinets
- Aggregators
- Exchanges

---

## What is being tested

### Retrieval Tests

- `findByType()`
- `findByParentId()`
- `findByTypeAndParentId()`

### Simple Explanation

These tests check whether the application can correctly search and retrieve network points.

---

### Cluster Creation Tests

- `insertCabinetClusters()`
- `insertAggregatorClusters()`
- `insertExchangeClusters()`

### Simple Explanation

These tests verify whether network devices are grouped and created properly.

---

### Parent Linking Tests

- `updatePoleParents()`
- `updateCabinetParents()`
- `updateAggregatorParents()`

### Simple Explanation

These tests make sure lower-level devices are connected to higher-level devices correctly.

Example:

> Pole → Cabinet → Aggregator → Exchange

---

# ClusteringServiceTests

## Purpose

Integration tests for the `ClusteringService` workflow responsible for generating the network hierarchy.

### Simple Explanation

This test checks the complete clustering process from start to finish.

Instead of testing one small method, it tests the entire workflow together.

---

## What is being tested

### `runFullPrediction()`

- Executes the full clustering process from start to finish

### Simple Explanation

This test runs the full prediction process exactly like the real application would.

---

### Workflow Validation

- Removes existing topology data
- Creates poles
- Creates cabinets
- Creates aggregators
- Creates exchanges
- Links hierarchy levels correctly

### Simple Explanation

The test checks whether all network layers are created in the correct order.

It verifies the full infrastructure generation pipeline.

---

# RoutingServiceTests

## Purpose

Integration tests for the `RoutingService` responsible for connection and routing prediction.

### Simple Explanation

This test checks whether the system can create complete routing paths across the network.

---

## What is being tested

### Connection Validation

- DROP connections
- FEEDER connections
- DISTRIBUTION connections
- TRUNK connections

### Simple Explanation

These tests verify all connection types used in the network.

Each connection represents part of the signal path.

---

## Why these tests matter

Routing determines how signals travel through the generated network.

### Simple Explanation

Routing is like creating roads between network devices.

If the routes are wrong:

- Devices cannot communicate
- Buildings may become unreachable
- Service predictions become incorrect

---

# UprnServiceTests

## Purpose

Tests the `UprnService` responsible for linking buildings with UK national addressing records.

### Simple Explanation

This test checks whether the service correctly links buildings to official UK address records.

---

## What is being tested

### `linksUprns()`

- Executes the UPRN linking process

### Simple Explanation

Runs the full UPRN linking operation.

---

### `linked_buildings_tableExists()`

- Confirms the expected schema structure is available

### Simple Explanation

Checks whether the required database table was created properly.

---

# KuwaibaProvisioningModelTest

## Purpose

Tests serialization and deserialization behavior of `KuwaibaProvisioningRequisition` objects.

### Simple Explanation

This test checks whether Java objects can safely convert to JSON and back again.

---

## What is being tested

### `test()`

- Serializes objects into JSON format
- Deserializes JSON back into Java objects
- Verifies Jackson `ObjectMapper` behavior
- Generates metadata template files

### Simple Explanation

The test ensures data can move safely between systems without losing information.

It checks whether:

- JSON generation works
- JSON reading works
- Data stays correct during conversion

---

# Summary of Test Coverage

| Category | Coverage | Status |
|---|---|---|
| Repository Tests | 5 implemented | 100% |
| Service Tests | 3 implemented | 100% |
| Model Tests | 1 implemented | 100% |
| Integration Tests | 2 end-to-end workflows | 100% |

### Simple Explanation

The project has tests for:

- Database operations
- Services
- Data models
- Full workflows

This provides good overall test coverage.

---

# Key Strengths

- Strong integration-level test coverage
- Proper use of `@SpringBootTest` and `@Transactional`
- Reliable database validation with `JdbcTemplate`
- Consistent setup using `@BeforeEach`

### Simple Explanation

The testing setup is strong because it:

- Tests real workflows
- Uses proper Spring Boot testing practices
- Verifies actual database results
- Keeps tests isolated and repeatable

---

# Areas for Improvement

- More edge case validation
- Better scalability and performance testing
- Increased negative test coverage
- Deeper serialization integrity validation

### Simple Explanation

The project can still improve by adding tests for:

- Very large datasets
- Invalid or broken inputs
- Performance under heavy load
- More detailed data validation

```
