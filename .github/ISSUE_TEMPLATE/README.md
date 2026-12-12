# Roberts Lab Issue Templates

This directory contains GitHub issue templates designed to help lab members effectively request help and report problems.

## Available Templates

### 1. Lab Support Request (Primary Template)
**File**: `lab-support-request.md`
**Use for**: Most issues including troubleshooting, tool problems, server issues, and general lab support requests.

**Key Features**:
- Categorized by most common issue types (based on analysis of 300+ closed issues)
- Comprehensive system information collection
- Structured error reporting
- Troubleshooting history tracking

### 2. Access Request
**File**: `access-request.md`  
**Use for**: Requesting access to lab computing resources (Raven, Klone, Gannet, GitHub, Slack)

**Key Features**:
- Pre-populated with common access scenarios
- Collects user and project information
- Sets expectations for processing time

### 3. Coding Issue (Legacy)
**File**: `coding-issue-legacy.md`
**Use for**: Specific code troubleshooting (most users should use Lab Support Request instead)

## Template Design

These templates were created based on analysis of closed issues from the past year, which showed:
- 40-45% Server/Infrastructure issues
- 25-30% Bioinformatics tools problems  
- 15-20% R/RStudio configuration issues
- 10-15% Data management problems
- 8-10% Access management requests

## Configuration

The `config.yml` file:
- Enables blank issues
- Provides links to Roberts Lab Slack and Handbook for additional resources

## Usage Guidelines

1. **Choose the right template**: Use Lab Support Request for most issues, Access Request for account setup
2. **Fill out all relevant sections**: The more information provided, the faster issues can be resolved
3. **Check existing resources**: Reference the handbook and previous issues before submitting
4. **Use appropriate urgency channels**: For urgent issues, also post in Slack

### Annual Handbook Review
**File**: `annual-handbook-review.md`  
**Use for**: The yearly handbook review checklist. Opened automatically each September 1 by the `annual-handbook-review.yml` workflow; the workflow uses this template's checklist, so edit only this file to change it.
