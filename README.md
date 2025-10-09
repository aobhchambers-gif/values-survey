<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Food Consumption Patterns: Present vs 2075</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            color: #333;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            padding: 40px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }
        
        h1 {
            text-align: center;
            color: #667eea;
            margin-bottom: 10px;
            font-size: 2.5em;
        }
        
        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 40px;
            font-size: 1.1em;
        }
        
        .plots-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(500px, 1fr));
            gap: 40px;
            margin-bottom: 30px;
        }
        
        .plot-section {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .plot-section h2 {
            text-align: center;
            color: #764ba2;
            margin-bottom: 20px;
            font-size: 1.8em;
        }
        
        .ternary-plot {
            width: 100%;
            max-width: 500px;
            margin: 0 auto;
            display: block;
            cursor: crosshair;
            background: white;
            border-radius: 10px;
        }
        
        .percentages-display {
            margin-top: 20px;
            padding: 15px;
            background: white;
            border-radius: 10px;
            text-align: center;
            min-height: 80px;
        }
        
        .percentages-display.empty {
            color: #999;
            font-style: italic;
        }
        
        .percentages-display.filled {
            font-weight: bold;
            font-size: 1.1em;
        }
        
        .percentage-row {
            margin: 5px 0;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        .percentage-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
        }
        
        .legend {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        .legend-item {
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 500;
        }
        
        .legend-color {
            width: 20px;
            height: 20px;
            border-radius: 50%;
            border: 2px solid #333;
        }
        
        .controls {
            text-align: center;
            margin-top: 30px;
            padding: 25px;
            background: #f8f9fa;
            border-radius: 15px;
        }
        
        button {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.1em;
            border-radius: 25px;
            cursor: pointer;
            margin: 5px;
            transition: transform 0.2s, box-shadow 0.2s;
            font-weight: 600;
        }
        
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }
        
        button:active {
            transform: translateY(0);
        }
        
        button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none;
        }
        
        .instructions {
            background: #e8f4f8;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 30px;
            border-left: 4px solid #667eea;
        }
        
        .instructions h3 {
            color: #667eea;
            margin-bottom: 10px;
        }
        
        .instructions p {
            color: #555;
            line-height: 1.6;
        }
        
        .data-collection {
            margin-top: 30px;
            padding: 25px;
            background: #fff3cd;
            border-radius: 15px;
            border-left: 4px solid #ffc107;
        }
        
        .data-collection h3 {
            color: #856404;
            margin-bottom: 15px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
            color: #555;
        }
        
        .form-group input {
            width: 100%;
            padding: 10px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 1em;
        }
        
        .submit-section {
            text-align: center;
            margin-top: 20px;
        }
        
        .response-data {
            margin-top: 20px;
            padding: 15px;
            background: white;
            border-radius: 10px;
            max-height: 200px;
            overflow-y: auto;
            font-family: monospace;
            font-size: 0.9em;
            white-space: pre-wrap;
            word-wrap: break-word;
            display: none;
        }
        
        .success-message {
            color: #28a745;
            font-weight: bold;
            margin-top: 15px;
            display: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🍽️ Food Consumption Patterns</h1>
        <p class="subtitle">Exploring the shift from homemade meals to molecular printers</p>
        
        <div class="instructions">
            <h3>📍 How to use:</h3>
            <p>Click once inside each triangle to place your data point representing consumption patterns. Each point shows the proportion of homemade meals, takeout, and molecular printer usage. The closer to a corner, the higher that category's percentage. You can click again to move your point.</p>
        </div>
        
        <div class="plots-container">
            <div class="plot-section">
                <h2>Present Day (2025)</h2>
                <svg class="ternary-plot" id="plot-present" viewBox="0 0 500 500">
                </svg>
                <div class="percentages-display empty" id="percentages-present">
                    Click inside the triangle to place your point
                </div>
                <div class="legend">
                    <div class="legend-item">
                        <div class="legend-color" style="background: #ff6b6b;"></div>
                        <span>Homemade Meals</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-color" style="background: #4ecdc4;"></div>
                        <span>Takeout</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-color" style="background: #95e1d3;"></div>
                        <span>Molecular Printers</span>
                    </div>
                </div>
            </div>
            
            <div class="plot-section">
                <h2>Future (2075)</h2>
                <svg class="ternary-plot" id="plot-2075" viewBox="0 0 500 500">
                </svg>
                <div class="percentages-display empty" id="percentages-2075">
                    Click inside the triangle to place your point
                </div>
                <div class="legend">
                    <div class="legend-item">
                        <div class="legend-color" style="background: #ff6b6b;"></div>
                        <span>Homemade Meals</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-color" style="background: #4ecdc4;"></div>
                        <span>Takeout</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-color" style="background: #95e1d3;"></div>
                        <span>Molecular Printers</span>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="data-collection">
            <h3>📋 Submit Your Response</h3>
            <p style="margin-bottom: 15px; color: #555;">Please provide your information and submit your data points.</p>
            
            <div class="form-group">
                <label for="participant-name">Name:</label>
                <input type="text" id="participant-name" placeholder="Enter your name">
            </div>
            
            <div class="form-group">
                <label for="participant-email">Email (optional):</label>
                <input type="email" id="participant-email" placeholder="Enter your email">
            </div>
            
            <div class="submit-section">
                <button onclick="submitResponse()" id="submit-btn">Submit Response</button>
                <button onclick="downloadResponse()">Download My Response</button>
                <button onclick="clearAllData()">Clear & Start Over</button>
            </div>
            
            <div class="success-message" id="success-message">
                ✅ Response submitted! Your data has been copied to clipboard. Please paste it into an email or form.
            </div>
            
            <div class="response-data" id="response-data"></div>
        </div>
    </div>

    <script>
        let currentPoints = {
            present: null,
            future: null
        };
        
        let currentCircles = {
            present: null,
            future: null
        };
        
        const size = 400;
        const margin = 50;
        const height = (Math.sqrt(3) / 2) * size;
        
        const vertices = {
            top: { x: 250, y: margin },
            left: { x: margin, y: margin + height },
            right: { x: margin + size, y: margin + height }
        };
        
        function initializePlot(svgId) {
            const svg = document.getElementById(svgId);
            
            const triangle = document.createElementNS('http://www.w3.org/2000/svg', 'polygon');
            const points = `${vertices.top.x},${vertices.top.y} ${vertices.left.x},${vertices.left.y} ${vertices.right.x},${vertices.right.y}`;
            triangle.setAttribute('points', points);
            triangle.setAttribute('fill', '#f0f0f0');
            triangle.setAttribute('stroke', '#333');
            triangle.setAttribute('stroke-width', '3');
            svg.appendChild(triangle);
            
            for (let i = 1; i < 10; i++) {
                const opacity = i === 5 ? 0.3 : 0.15;
                drawGridLine(svg, i / 10, opacity);
            }
            
            addLabel(svg, 'Homemade Meals', vertices.top.x, vertices.top.y - 20, 'middle');
            addLabel(svg, 'Takeout', vertices.left.x - 60, vertices.left.y + 20, 'start');
            addLabel(svg, 'Molecular Printers', vertices.right.x + 60, vertices.right.y + 20, 'end');
            
            addPercentageMarkers(svg);
        }
        
        function drawGridLine(svg, t, opacity) {
            const colors = ['#ff6b6b', '#4ecdc4', '#95e1d3'];
            
            drawLine(svg, 
                lerp(vertices.left, vertices.top, t),
                lerp(vertices.right, vertices.top, t),
                colors[0], opacity);
            
            drawLine(svg,
                lerp(vertices.top, vertices.left, t),
                lerp(vertices.right, vertices.left, t),
                colors[1], opacity);
            
            drawLine(svg,
                lerp(vertices.top, vertices.right, t),
                lerp(vertices.left, vertices.right, t),
                colors[2], opacity);
        }
        
        function drawLine(svg, p1, p2, color, opacity) {
            const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
            line.setAttribute('x1', p1.x);
            line.setAttribute('y1', p1.y);
            line.setAttribute('x2', p2.x);
            line.setAttribute('y2', p2.y);
            line.setAttribute('stroke', color);
            line.setAttribute('stroke-width', '1');
            line.setAttribute('opacity', opacity);
            svg.appendChild(line);
        }
        
        function lerp(p1, p2, t) {
            return {
                x: p1.x + (p2.x - p1.x) * t,
                y: p1.y + (p2.y - p1.y) * t
            };
        }
        
        function addLabel(svg, text, x, y, anchor) {
            const label = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            label.textContent = text;
            label.setAttribute('x', x);
            label.setAttribute('y', y);
            label.setAttribute('text-anchor', anchor);
            label.setAttribute('font-size', '16');
            label.setAttribute('font-weight', 'bold');
            label.setAttribute('fill', '#333');
            svg.appendChild(label);
        }
        
        function addPercentageMarkers(svg) {
            const markers = [0, 25, 50, 75, 100];
            markers.forEach(pct => {
                const t = pct / 100;
                const pos = lerp(vertices.left, vertices.right, t);
                addSmallLabel(svg, `${pct}%`, pos.x, pos.y + 20);
            });
        }
        
        function addSmallLabel(svg, text, x, y) {
            const label = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            label.textContent = text;
            label.setAttribute('x', x);
            label.setAttribute('y', y);
            label.setAttribute('text-anchor', 'middle');
            label.setAttribute('font-size', '12');
            label.setAttribute('fill', '#666');
            svg.appendChild(label);
        }
        
        function isPointInTriangle(p, v1, v2, v3) {
            const area = 0.5 * (-v2.y * v3.x + v1.y * (-v2.x + v3.x) + v1.x * (v2.y - v3.y) + v2.x * v3.y);
            const s = 1 / (2 * area) * (v1.y * v3.x - v1.x * v3.y + (v3.y - v1.y) * p.x + (v1.x - v3.x) * p.y);
            const t = 1 / (2 * area) * (v1.x * v2.y - v1.y * v2.x + (v1.y - v2.y) * p.x + (v2.x - v1.x) * p.y);
            return s >= 0 && t >= 0 && (s + t) <= 1;
        }
        
        function cartesianToBarycentric(p) {
            const v0 = { x: vertices.right.x - vertices.top.x, y: vertices.right.y - vertices.top.y };
            const v1 = { x: vertices.left.x - vertices.top.x, y: vertices.left.y - vertices.top.y };
            const v2 = { x: p.x - vertices.top.x, y: p.y - vertices.top.y };
            
            const d00 = v0.x * v0.x + v0.y * v0.y;
            const d01 = v0.x * v1.x + v0.y * v1.y;
            const d11 = v1.x * v1.x + v1.y * v1.y;
            const d20 = v2.x * v0.x + v2.y * v0.y;
            const d21 = v2.x * v1.x + v2.y * v1.y;
            
            const denom = d00 * d11 - d01 * d01;
            const v = (d11 * d20 - d01 * d21) / denom;
            const w = (d00 * d21 - d01 * d20) / denom;
            const u = 1 - v - w;
            
            return {
                homemade: Math.round(u * 100),
                takeout: Math.round(w * 100),
                molecular: Math.round(v * 100)
            };
        }
        
        function updatePercentageDisplay(type, coords) {
            const displayId = `percentages-${type}`;
            const display = document.getElementById(displayId);
            
            if (coords) {
                display.className = 'percentages-display filled';
                display.innerHTML = `
                    <div class="percentage-row">
                        <div class="percentage-dot" style="background: #ff6b6b;"></div>
                        <span>Homemade Meals: ${coords.homemade}%</span>
                    </div>
                    <div class="percentage-row">
                        <div class="percentage-dot" style="background: #4ecdc4;"></div>
                        <span>Takeout: ${coords.takeout}%</span>
                    </div>
                    <div class="percentage-row">
                        <div class="percentage-dot" style="background: #95e1d3;"></div>
                        <span>Molecular Printers: ${coords.molecular}%</span>
                    </div>
                `;
            } else {
                display.className = 'percentages-display empty';
                display.textContent = 'Click inside the triangle to place your point';
            }
        }
        
        function addPoint(svgId, x, y) {
            const svg = document.getElementById(svgId);
            const point = { x, y };
            
            if (!isPointInTriangle(point, vertices.top, vertices.left, vertices.right)) {
                return;
            }
            
            const coords = cartesianToBarycentric(point);
            const dataType = svgId === 'plot-present' ? 'present' : 'future';
            
            if (currentCircles[dataType]) {
                svg.removeChild(currentCircles[dataType]);
            }
            
            currentPoints[dataType] = {
                x, y,
                homemade: coords.homemade,
                takeout: coords.takeout,
                molecular: coords.molecular
            };
            
            const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
            circle.setAttribute('cx', x);
            circle.setAttribute('cy', y);
            circle.setAttribute('r', '8');
            circle.setAttribute('fill', dataType === 'present' ? '#667eea' : '#764ba2');
            circle.setAttribute('stroke', 'white');
            circle.setAttribute('stroke-width', '3');
            circle.setAttribute('opacity', '0.9');
            
            const title = document.createElementNS('http://www.w3.org/2000/svg', 'title');
            title.textContent = `Homemade: ${coords.homemade}%, Takeout: ${coords.takeout}%, Molecular: ${coords.molecular}%`;
            circle.appendChild(title);
            
            svg.appendChild(circle);
            currentCircles[dataType] = circle;
            
            updatePercentageDisplay(dataType, coords);
        }
        
        function clearAllData() {
            currentPoints.present = null;
            currentPoints.future = null;
            
            document.getElementById('participant-name').value = '';
            document.getElementById('participant-email').value = '';
            document.getElementById('success-message').style.display = 'none';
            document.getElementById('response-data').style.display = 'none';
            
            reinitializePlot('plot-present');
            reinitializePlot('plot-2075');
            updatePercentageDisplay('present', null);
            updatePercentageDisplay('2075', null);
        }
        
        function reinitializePlot(svgId) {
            const svg = document.getElementById(svgId);
            svg.innerHTML = '';
            initializePlot(svgId);
            
            const dataType = svgId === 'plot-present' ? 'present' : 'future';
            currentCircles[dataType] = null;
        }
        
        function generateResponseData() {
            const name = document.getElementById('participant-name').value.trim();
            const email = document.getElementById('participant-email').value.trim();
            
            if (!name) {
                alert('Please enter your name before submitting.');
                return null;
            }
            
            if (!currentPoints.present || !currentPoints.future) {
                alert('Please place a point in both triangles before submitting.');
                return null;
            }
            
            return {
                timestamp: new Date().toISOString(),
                participantName: name,
                participantEmail: email || 'Not provided',
                presentDay2025: {
                    homemadeMeals: currentPoints.present.homemade,
                    takeout: currentPoints.present.takeout,
                    molecularPrinters: currentPoints.present.molecular
                },
                future2075: {
                    homemadeMeals: currentPoints.future.homemade,
                    takeout: currentPoints.future.takeout,
                    molecularPrinters: currentPoints.future.molecular
                }
            };
        }
        
        function submitResponse() {
            const data = generateResponseData();
            if (!data) return;
            
            const dataString = JSON.stringify(data, null, 2);
            document.getElementById('response-data').textContent = dataString;
            document.getElementById('response-data').style.display = 'block';
            
            navigator.clipboard.writeText(dataString).then(() => {
                document.getElementById('success-message').style.display = 'block';
                setTimeout(() => {
                    document.getElementById('success-message').style.display = 'none';
                }, 5000);
            }).catch(() => {
                alert('Data generated! Please manually copy the data below.');
                document.getElementById('response-data').style.display = 'block';
            });
        }
        
        function downloadResponse() {
            const data = generateResponseData();
            if (!data) return;
            
            const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            const filename = `food-consumption-${data.participantName.replace(/\s+/g, '-')}-${Date.now()}.json`;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }
        
        document.getElementById('plot-present').addEventListener('click', function(e) {
            const rect = this.getBoundingClientRect();
            const x = (e.clientX - rect.left) * (500 / rect.width);
            const y = (e.clientY - rect.top) * (500 / rect.height);
            addPoint('plot-present', x, y);
        });
        
        document.getElementById('plot-2075').addEventListener('click', function(e) {
            const rect = this.getBoundingClientRect();
            const x = (e.clientX - rect.left) * (500 / rect.width);
            const y = (e.clientY - rect.top) * (500 / rect.height);
            addPoint('plot-2075', x, y);
        });
        
        initializePlot('plot-present');
        initializePlot('plot-2075');
    </script>
</body>
</html>
