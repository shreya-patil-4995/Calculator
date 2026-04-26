const express = require('express');
const app = express();
app.use(express.json());

app.post('/calculate', (req, res) => {
    const { num1, num2, operation } = req.body;

    if (num1 === undefined || num2 === undefined || !operation) {
        return res.status(400).json({ error: 'num1, num2, and operation are required' });
    }

    let result;
    switch (operation) {
        case 'add':
            result = num1 + num2;
            break;
        case 'subtract':
            result = num1 - num2;
            break;
        case 'multiply':
            result = num1 * num2;
            break;
        case 'divide':
            if (num2 === 0) return res.status(400).json({ error: 'Cannot divide by zero' });
            result = num1 / num2;
            break;
        case 'power':
            result = Math.pow(num1, num2);
            break;
        case 'modulo':
            if (num2 === 0) return res.status(400).json({ error: 'Cannot modulo by zero' });
            result = num1 % num2;
            break;
        default:
            return res.status(400).json({ error: `Unknown operation: ${operation}` });
    }

    res.json({ success: true, num1, num2, operation, result });
});

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => console.log(`Calculator API running on port ${PORT}`));