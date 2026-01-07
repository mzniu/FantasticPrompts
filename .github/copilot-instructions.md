# FantasticPrompts - Copilot Instructions

## Project Overview
This is a curated collection of high-quality prompts that the author has found effective and valuable. The repository serves as a personal knowledge base for prompt engineering, currently focusing on Chinese-language prompts for AI image generation, particularly specialized in creating detailed knowledge decomposition illustrations ("全景式知识分解图").

## Repository Structure
- **Root**: Contains project README
- **NanoBanana/**: Collection of specialized prompt templates organized by topic
  - Each file contains a complete prompt template for a specific illustration category
  - Files may use `.md` extension or no extension at all

## Content Architecture
Each prompt template follows a consistent structure:

1. **Role Definition**: Defines the AI persona (e.g., "顶尖宠物科普插画设计师" - top pet science illustration designer)
2. **Task Objective**: Clear description of what to generate based on user input
3. **Visual Specifications**: Detailed breakdown including:
   - **模块A-F**: Six core content modules (origin, main subject, characteristics, usage, items, detail zoom)
   - Main subject placement (always center) with surrounding knowledge elements
   - Connection structures (lines, arrows, frameworks)
4. **Style Guidelines**: Color palette, texture, artistic references, output format (4K, portrait orientation)
5. **Target Subject**: Variable placeholder at the end (e.g., 【布偶猫】, 【柴胡】)

## Pattern: "全景式知识分解图" (Panoramic Knowledge Decomposition Diagram)
This is the core design pattern used across all templates:
- **Central placement**: Main subject in the middle
- **Radial layout**: Information modules arranged around the center
- **Visual linking**: Lines and arrows connecting elements
- **Mixed media**: Illustration + icons + labels + annotations
- **Handwritten style**: Notes in casual Chinese handwriting style
- **Warm backgrounds**: Beige, light gray, paper texture

## Adding New Prompts
When adding new prompts to the collection:
1. **Quality First**: Only add prompts that have been tested and produce excellent results
2. **For Image Generation Prompts** (current focus):
   - Follow the existing 6-module structure (模块A-F) if applicable
   - Specify exact visual arrangement and connection methods
   - Include artistic style references (mention specific artists or styles)
   - Define color palette appropriate for the subject domain
   - End with a placeholder for the target subject in 【brackets】
   - Use consistent terminology: "高清插画", "科普设计", "全景式", "手稿形式"
3. **Document the Purpose**: Include a clear description of what the prompt achieves
4. **Organize by Category**: Create subdirectories for different prompt types or domains

## File Naming Conventions
- Use descriptive Chinese names that clearly indicate the prompt's purpose
- No strict extension requirement (both `.md` and no extension are acceptable)
- Organize related prompts within topic-based subdirectories
- Keep names concise but meaningful (e.g., "宠物介绍插画", "本草插画")

## Examples from Codebase
- [宠物介绍插画.md](NanoBanana/宠物介绍插画.md): Pet illustration template with 6 modules covering breed origin, characteristics, temperament, care, items, and detail zoom
- [本草插画](NanoBanana/本草插画): Herbal medicine template following same structure adapted for medicinal plants

## Key Terminology
- **全景式**: Panoramic/comprehensive view
- **知识分解图**: Knowledge decomposition diagram
- **模块**: Module (A-F standard structure)
- **设计手稿**: Design manuscript style
- **科普海报**: Science popularization poster

## Quality Standards
- All prompts should produce **4K高清** (4K high-resolution) outputs
- Maintain **纵向构图** (portrait orientation) for consistency
- Include **清晰留白** (clear white space) for readability
- Reference real artists or established illustration styles for quality benchmarking
