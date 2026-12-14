# PTCSC.WindchillBlock

This ThingWorx building block retrieves Windchill part and manufacturing data through the OData Connector. The demo mashup shows how to navigate bills of materials, inspect part attributes and documents, and view process plans.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.WindchillBlock/releases/tag/v1.0.0) ? [User manual](https://github.com/Velotic-Field/PTCSC.WindchillBlock/releases/download/v1.0.0/PTCSC.WindchillBlock_V1.0.0_UserManual.docx) ? [Demo video](https://github.com/Velotic-Field/PTCSC.WindchillBlock/releases/download/v1.0.0/WindchillBlock.UI.DEMO.Short.mp4)

## Requirements

The manual documents ThingWorx 9.5.0, PTC Common Building Blocks and Solution Framework 9.5.0 b04, and Integration Runtime 8.0.15-b2200. You also need a reachable Windchill instance and credentials authorized for the data you want to retrieve.

## Install and try the demo

1. Install the PTC base common building blocks and start Integration Runtime.
2. Import `PTCSC.WindchillBlock_V1.0.0_Entities.xml` from the release using ThingWorx Composer.
3. In Composer, open `PTCSC.WindchillBlock.MPMLink_ODataConnector` and configure the Windchill URL and credentials.
4. Open `PTCSC.WindchillBlock.Demo_MU` and enter a part or process-plan ID from your Windchill instance. For a first check, run **GetPartAttributes** using a known part ID.

| Task | Services |
| --- | --- |
| Explore bills of materials | `GetEBOM` and `GetMBOM` accept a part ID and a depth of at least 1. |
| Inspect a part | `GetPartAttributes`, `GetPartDocuments`, `GetPartWhereUsed`, and `GetPartHistory`. For documents, select `DescribedBy` or `References`. |
| Inspect manufacturing plans | `GetPartProcessPlans`, `GetProcessPlanSteps`, and `GetProcessPlanStepDetails`. |
| Find a visualization | `GetVisualization` returns the default representation?s PVZ download URL when available. |

If the tree looks incorrect after running multiple operations, refresh the demo mashup and retry. For the underlying service contracts, see the user manual and `PTCSC.WindchillBlock.Management_TS` in Composer.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
