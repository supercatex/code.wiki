F ( position p , value alpha , value beta )

    if b = 0
        or depth reaches the cut-off threshold
        or time is running up
        or some other constraints are met
    then
        return h ( p );
    else
        m := alpha;
        for i := 1 to b do
            t := - F ( pi , -beta, -m );
            if t > m then
                m := t;
            if m >= beta then
                return m;

    return m;

h ( p )

    if depth of p is 0 or even then
        return f ( p );
    else 
        return - f ( p );