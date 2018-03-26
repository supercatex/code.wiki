DFS ( node N0 )

    Stack_Init ( S );
    Push ( S , ( null , N0 ) );
    while Stack_Empty ( S ) is FALSE do
        ( current , N ) := Pop ( S );
        R := next ( current , N );
        if R is null then
            continue;
        if R is a goal then
            return success;
        Push ( S , ( R , N ));
        if R is already in S then
            continue;
        Push ( S , ( null , R ));

    return fail;