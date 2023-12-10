# Archive

.m4b

# Zap Files
A collection of multiple image files, generally 1 for color, 1 for transparency

    Partial Hex editor view of file back_01_03.zap in w1z01n020.m4b

    Header at 0x00000000
    20 00 00 00									<< header size
    02 00 00 00									<< maybe amount of channels? Never seen anything other than 2
    0a 00 00 00 0a 00 00 00						<< ???

    a8 0c 00 00									<< length of jpg data for color
    52 0c 00 00									<< length of jpg data for alpha mask
    80 00 00 00 80 00 00 00						<< width and height?

    Color data at 0x00000020
    ff d8 ff e0 00 10 4a 46 49 46 00			<< beginning of JFIF data
    ...
    50 ab da 8f 40 3f ff d9						<< end of JFIF data

    Alpha data at 0x00000cc8
    ff d8 ff e0 00 10 4a 46 49 46 00			<< beginning of JFIF data
    ...
    8a ef 68 a2 8a 28 a2 bf ff d9				<< end of JFIF data

    End of the file at 0x0000191a

# Sound Files
.s00