# Allure Reports Implementation

This enhanced system provides comprehensive test reporting for the Integration and tests and VIPER components tests with historical tracking and CodeCov integration. 

## Features

### 🔍 Individual Component Reports
- **TestVIPER Integration**: Workflow integration tests
- **ToolVIPER**: ToolVIPER component tests  
- **XRadio**: Xarray radio astronomy data IO tests
- **GraphVIPER**: Tests for Dask based MapReduce for Multi-Xarray datasets
- **AstroVIPER**: Radio interferometry data processing tests

### 📊 Enhanced Capabilities
- **Allure History Preservation**: Maintains test trend data across runs
- **CodeCov Badge Integration**: Direct links to coverage reports for each component
- **Back Navigation**: Easy navigation from individual reports to summary
- **Responsive Design**: Optimized for desktop and mobile viewing
- **Real-time Statistics**: Live test and coverage metrics

## Architecture

### Workflow Integration
The system integrates with GitHub Actions to:
1. Clone all component repositories
2. Run pytest tests with Allure reporting for each component
3. Preserve and restore historical test data
4. Generate individual Allure reports with custom styling
5. Create a unified summary dashboard
6. Deploy to `gh-pages-staging` branch for staging

### File Structure
```
allure-report/
├── index.html                 # Main summary dashboard
├── testviper/                 # Individual component reports
│   ├── index.html
│   ├── history/              # Historical trend data
│   └── plugins/              # Custom back-link functionality
├── toolviper/
├── xradio/
├── graphviper/
├── astroviper/
└── allure-history/           # Preserved history for next run
    ├── testviper/
    ├── toolviper/
    ├── xradio/
    ├── graphviper/
    └── astroviper/
```

## Scripts

### enhanced_report_generator.py
Generates individual Allure reports for each component with:
- Historical data preservation
- Custom back-link navigation
- Environment metadata
- Error handling for missing components

### enhanced_summary_generator.py
Creates the main dashboard with:
- Component test statistics
- Coverage information with visual progress bars
- CodeCov badge integration
- Overall project metrics

## Configuration

### Component Configuration
Each component is configured with:
```python
{
    'name': 'component_name',
    'display_name': 'Display Name',
    'description': 'Component description',
    'path': 'relative/path',
    'test_path': 'tests',
    'icon': '🔬',
    'codecov_url': 'https://app.codecov.io/gh/casangi/component_name',
    'codecov_badge': 'https://codecov.io/gh/casangi/component_name/branch/main/graph/badge.svg'
}
```

### GitHub Actions Workflow
See testviper/ci/README.md for more details. The workflow is configured to:
- Run on all branches for testing
- Deploy to `gh-pages-testing` branch
- Preserve history between runs
- Handle missing components gracefully

## Deployment

### Main
- **Source**: Main branch (for production)
- **Deployment**: `gh-pages` 
- **Destination Dir**: `main` (production environment)

### Branches
- **Source**: Any branch (for testing)
- **Deployment**: `gh-pages` 
- **Destination Dir**: `staging` (staging environment)


### Access URLs
- **Production**: `https://casangi.github.io/testviper/main/`
- **Staging**: `https://casangi.github.io/testviper/staging/`
- **Individual Reports**: `https://casangi.github.io/testviper/{channel}{component_name}/`

## History Management

The system automatically:
1. **Preserves**: Copies history from previous deployments
2. **Restores**: Applies history to new test runs for trend analysis
3. **Updates**: Saves new history data for future runs

### History Structure
```
allure-history/
└── {component_name}/
    ├── history.json          # Test execution trends
    ├── trend.json           # Performance trends  
    └── categories.json      # Test categorization
```

## CodeCov Integration

Each component card includes:
- **Live Badge**: Real-time coverage status from CodeCov
- **Direct Link**: Click-through to detailed coverage reports
- **Hover Effects**: Visual feedback for interactive elements

### CodeCov URLs
- **ToolVIPER**: https://app.codecov.io/gh/casangi/toolviper  
- **XRadio**: https://app.codecov.io/gh/casangi/xradio
- **GraphVIPER**: https://app.codecov.io/gh/casangi/graphviper
- **AstroVIPER**: https://app.codecov.io/gh/casangi/astroviper

## Customization

### Adding New Components
1. Add component configuration to both scripts
2. Ensure component repository has `tests/` directory
3. Update workflow if special dependencies needed

### Styling Modifications  
- **Summary Page**: Edit `enhanced_summary_generator.py` CSS section
- **Individual Reports**: Modify `add_back_link_to_report()` function
- **Icons**: Update component configuration icons

### Testing Locally
```bash
# Install dependencies
pip install pytest allure-pytest coverage

# Run enhanced report generation
python scripts/enhanced_report_generator.py

# Generate summary page
python scripts/enhanced_summary_generator.py

# View results
open allure-report/index.html
```

## Understanding the Plots

.....
