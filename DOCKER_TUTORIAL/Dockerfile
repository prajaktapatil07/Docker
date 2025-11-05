# Base Image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Copy project files
COPY . .

# Install dependencies directly
RUN pip install flask

# Expose port
EXPOSE 8090

# Run the app
CMD ["python", "app.py"]

