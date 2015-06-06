## Interacting with CraftGuide
CraftGuide's API is built largely around polling objects for information. Those objects must first be registered with CraftGuide (typically during game startup). The most convenient way to do so is to create an instance of an object extending [CraftGuideAPIObject](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/CraftGuideAPIObject.java), which automatically registers itself during construction.

Typical usage:

	class DoohickeyRecipes extends CraftGuideAPIObject implements RecipeProvider
	{
		// ...
	}

	// In the @Mod class
	@EventHandler
	public void init(FMLInitializationEvent event)
	{
		if(Loader.isModLoaded("craftguide"))
		{
			try
			{
				Class.forName("mymod.integration.craftguide.DoohickeyRecipes").newInstance();
				Class.forName("mymod.integration.craftguide.AnotherThing").newInstance();
			}
			catch (ReflectiveOperationException e)
			{
				e.printStackTrace();
			}
		}
	}



## Adding recipes to display
When CraftGuide builds its list of recipes to display, it first polls every api object that implements [RecipeProvider](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/RecipeProvider.java). The RecipeProvider can then add recipes through the [RecipeGenerator](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/RecipeGenerator.java) instance, implemented by CraftGuide, it is given.

### The easy way
Easiest to demonstrate, this method of providing recipes can be summarized in steps:

* Layout the recipe, by creating an array of [Slot](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/Slot.java) objects.
* Pass this array to the RecipeGenerator, plus an ItemStack to represent the type of recipe, getting back a [RecipeTemplate](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/RecipeTemplate.java)
* (Optional) Change the width and height of the template
* For each recipe, construct an Object[] containing the data used by the Slot[] array.

Example:

	class DoohickeyRecipes extends CraftGuideAPIObject implements RecipeProvider
	{
		@Override
		public void generateRecipes(RecipeGenerator generator)
		{
			ItemStack doohickeyMachine = MyAPI.getBlockItem("doohickey");
			
			RecipeTemplate template = generator.createRecipeTemplate(
					new Slot[]{
							new ItemSlot(12, 21, 16, 16, true).drawOwnBackground(true),
							new ItemSlot(50, 21, 16, 16, true).setSlotType(SlotType.OUTPUT_SLOT).drawOwnBackground(true),
							new ItemSlot(31, 21, 16, 16, true).setSlotType(SlotType.MACHINE_SLOT).drawOwnBackground(false),
					}, doohickeyMachine);
			
			for(DoohickeyRecipe recipe: MyAPI.getDoohickeyRecipes())
			{
				recipeGenerator.addRecipe(template,
						new Object[] {
								recipe.getInput(),
								recipe.getOutput(),
								doohickeyMachine
						});
			}
		}
	}


### The do-it-yourself way
At a lower level, you can create your own objects that implement [CraftGuideRecipe](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/CraftGuideRecipe.java), then add them through RecipeGenerator's

	public void addRecipe(CraftGuideRecipe recipe, ItemStack craftingType);

method. This is more powerful, as the above-described Slot-based method is just a layer of abstraction implemented using this lower-level API, but it is also more work as it requires implementing any rendering and user interaction necessary.


## Filtering out recipes that shouldn't be displayed
API object implementing either [BasicRecipeFilter](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/BasicRecipeFilter.java) or [RecipeFilter](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/RecipeFilter.java) are given the opportunity to remove recipes once all of the RecipeProviders have added recipes. BasicRecipeFilter only answers true or false as to whether to keep each recipe, while RecipeFilter has full mutable access to the recipe list for each type of recipe, and is able to insert, delete, and re-order contents.

Example:

	// Hides recipes that use diamonds as input
	class DiamondFilter extends CraftGuideAPIObject implements BasicRecipeFilter
	{
		@Override
		public boolean shouldKeepRecipe(CraftGuideRecipe recipe, ItemStack recipeType)
		{
			ItemStack diamond = new ItemStack(Items.diamond);
			
			if(recipe instanceof CraftGuideRecipeExtra1)
			{
				return !((CraftGuideRecipeExtra1)recipe).containsItem(diamond, SlotType.INPUT_SLOT);
			}
			else
			{
				return !recipe.containsItem(diamond);
			}
		}
	}

## Minor tasks
### Adding information to item tooltips displayed within CraftGuide
When CraftGuide gets the mouseover text of an ItemStack, it also polls objects implementing [StackInfoSource](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/StackInfoSource.java), each of which may either return a String containing a line of text to append to the tooltip, or null. These objects are registered using [StackInfo](https://github.com/Uristqwerty/CraftGuide/blob/master/src/main/java/uristqwerty/CraftGuide/api/StackInfo.java).addSource(object), rather than, or in addition to, .

This is typically used for displaying the energy value of an item, or other information associated with an ItemStack and not a recipe.

Example:

	class DiamondTooltip implements StackInfoSource
	{
		public DiamondTooltip()
		{
			StackInfo.addSource(this);
		}

		@Override
		public String getInfo(ItemStack stack)
		{
			if(stack.getItem() == Items.diamond)
			{
				return "Ooh, shiny!";
			}
			
			return null;
		}
	}


### Reloading the list of displayed recipes
CraftGuide will reload its list of recipes when either of the following methods are invoked:

    uristqwerty.CraftGuide.ReflectionAPI.reloadRecipes()
    uristqwerty.CraftGuide.api.Util.instance.reloadRecipes()

