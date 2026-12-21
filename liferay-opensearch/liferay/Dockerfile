# Use an official Liferay image as parent image
FROM liferay/dxp:2025.q1.31-lts-slim-d11.0.40-20261218110041

# Copy the license key to the container ($LIFERAY_HOME is defined in the parent image)
COPY --chown=liferay:liferay activation-key-dxpdevelopment-7.4-developeractivationkeys.xml $LIFERAY_HOME/deploy

# Deploy Liferay OpenSearch2 connectors to the container
COPY --chown=liferay:liferay ./lpkg/ $LIFERAY_HOME/deploy

# Configure Liferay to point to an external OpenSearch container for production use and disable elastic7 bundles
COPY --chown=liferay:liferay ./configs/ $LIFERAY_HOME/osgi/configs/
