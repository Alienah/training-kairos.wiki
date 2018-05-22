# 21-05-2018 - Conceptos de ES6

## Template strings

Podemos recorrer un string como un array con toString().

## Rest operator

### Destructuring 

Me extrae del array lo que sea y me lo trata como un elemento separado.

    it('eliminate `arguments`!!!', () => {
        const fn = (...args) => {return args};
    
        const [firstArg, ...rest] = fn(1, 2, 3);
    
        assert.deepEqual(1, firstArg);
        assert.deepEqual([2, 3], rest);
    });
    it('destructuring with two arguments and rest', () => {
        const fn = (...args) => {return args};
    
        const [firstArg, secondArg, ...rest] = fn(1, 2, 3);
    
        assert.deepEqual(1, firstArg);
        assert.deepEqual(2, secondArg);
        assert.deepEqual([3], rest);
    });
