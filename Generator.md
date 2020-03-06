_**# How Generator Class works**_

The handler file(which contains GeneratorsHandler) is responsible to integrate all the modules, serving as a facade to the user, through a dataset dict based given.
Basically, your file needs to have the required arguments to a valid construction of the desired output, and they can't be missed or malformed. It's important that arguments fit in with the Spec section for good use of the code. The arguments are id, size, fields, format, serializers.

_**Methods within:**_

_**def get_valid_specification:**_
This method will do the verification of your dataset to match the required parameters. When one of the passed parameters inside the dataset is wrong, the generator will raise a friendly Exception telling whats needs to be changed inside. The dict must start with the 'dataset' key, to work right.

_**def generate_dataframe:**_ 
This method has the response to generate the Dataframe with the dataset already checked and validated, calculating the size and numbers of fields that need to be filled inside the Dataframe. The generators class is based on the datatypes found in the generators folder, to get the right types, and form the DF correctly.

_**def write_dataframe:**_ 
If you need to write down your Dataframe(dict) and transform it into a String Type(maintaining the dict look), you can use this method. It will write everything you need! :)
