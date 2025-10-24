# Sample Recipe Repository

This repository contains a collection of recipes in JSON format for testing the Recipe Collection App.

## Repository Structure

```
recipes/
├── breakfast/
│   ├── pancakes.json
│   └── overnight-oats.json
├── lunch/
│   ├── caesar-salad.json
│   └── grilled-cheese.json
├── dinner/
│   ├── spaghetti-carbonara.json
│   ├── chicken-stir-fry.json
│   └── vegetarian-curry.json
├── dessert/
│   ├── chocolate-chip-cookies.json
│   └── tiramisu.json
└── snacks/
    └── hummus.json
```

## Recipe JSON Format

Each recipe follows the standardized JSON format with the following structure:

### Required Fields
- `name`: Recipe title
- `ingredients`: Array of ingredient objects with name, quantity, unit, and optional notes
- `steps`: Array of cooking step objects with order, instruction, optional duration and notes

### Optional Fields
- `source`: Source website or publication
- `credit`: Recipe author or creator
- `description`: Brief description of the recipe
- `keywords`: Array of searchable keywords
- `categories`: Array of category tags
- `prep_time`: Preparation time in ISO 8601 duration format (PT15M = 15 minutes)
- `cook_time`: Cooking time in ISO 8601 duration format
- `servings`: Number of servings the recipe makes
- `notes`: Additional recipe notes or tips
- `media_urls`: Array of image URLs for the recipe

### Dietary Restrictions and Categories

Recipes include various dietary restriction tags in the keywords field:
- `vegetarian`: Contains no meat
- `vegan`: Contains no animal products
- `gluten-free`: Contains no gluten
- `dairy-free`: Contains no dairy products
- `low-carb`: Low carbohydrate content
- `quick`: Can be prepared in 30 minutes or less

### Example Recipe Structure

```json
{
  "name": "Recipe Name",
  "source": "https://example.com/recipe",
  "credit": "Chef Name",
  "description": "A delicious and easy recipe",
  "keywords": ["quick", "vegetarian", "comfort-food"],
  "categories": ["dinner", "italian"],
  "prep_time": "PT15M",
  "cook_time": "PT30M",
  "servings": 4,
  "ingredients": [
    {
      "name": "Ingredient Name",
      "quantity": 2,
      "unit": "cups",
      "notes": "Optional preparation notes"
    }
  ],
  "steps": [
    {
      "order": 1,
      "instruction": "Detailed cooking instruction",
      "duration": "PT5M",
      "notes": "Optional step notes"
    }
  ],
  "notes": "Additional tips or variations",
  "media_urls": [
    "https://example.com/recipe-image.jpg"
  ]
}
```

## Testing Features

This sample collection includes:
- Recipes with different cooking times (5 minutes to 2+ hours)
- Various dietary restrictions (vegetarian, vegan, gluten-free, dairy-free)
- Different complexity levels (simple to advanced)
- Recipes with and without optional fields
- Various measurement units and ingredient formats
- Different media URL formats for testing image handling
- Multiple categories and keyword combinations