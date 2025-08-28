from io import TextIOWrapper
from random import randrange
def generateUUID(parameters: dict|int = None) -> str:
    characters = (
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I',
    'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R',
    'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', '0',
    '1', '2', '3', '4', '5', '6', '7', '8', '9'
    )
    defaultParameters = {
        'first': 8,
        'middle': 4,
        'last': 12,
        'total': 5
    }
    maximumAttempts = 500
    def generator(parameters, attempts = 1):
        file: TextIOWrapper
        uniqueIdentifier = ""
        total = parameters['total']
        lastIndex = total - 1
        for index in range(total):
            if index == 0:
                for _ in range(parameters['first']):
                    uniqueIdentifier += characters[randrange(len(characters))]
                uniqueIdentifier += "-"
            elif index == lastIndex:
                for _ in range(parameters['last']):
                    uniqueIdentifier += characters[randrange(len(characters))]
            else:
                for _ in range(parameters['middle']):
                    uniqueIdentifier += characters[randrange(len(characters))]
                uniqueIdentifier += "-"
        try:
            file = open('USED_IDENTIFIERS', 'r+')
        except:
            file = open('USED_IDENTIFIERS', 'x+')
        reference = file.read().strip()
        if uniqueIdentifier in reference:
            file.close()
            if attempts < maximumAttempts:
                try:
                    return generator(parameters, (attempts + 1))
                except:
                    return generator(parameters, (attempts + 1))
            else:
                raise RecursionError(f'Unique identifier unable to be generated within the permissible {maximumAttempts} attempts.')
        else:
            if len(reference) > 0:
                file.write((":" + uniqueIdentifier))
            else:
                file.write(uniqueIdentifier)
            file.close()
            return uniqueIdentifier
    newParameters = {**defaultParameters}
    if type(parameters) == int:
        newParameters['total'] = max(parameters.__ceil__(), 2)
    elif type(parameters) == dict:
        for index in newParameters:
            value: int
            try:
                value = int(parameters[index])
            except:
                value = int(newParameters[index])
            newParameters[index] = value
    parameters = newParameters
    return generator(parameters)
