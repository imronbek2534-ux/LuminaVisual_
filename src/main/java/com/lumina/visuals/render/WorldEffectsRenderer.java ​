package com.lumina.visuals.render;

import com.lumina.visuals.config.ModuleManager;
import com.mojang.blaze3d.systems.RenderSystem;
import net.fabricmc.fabric.api.client.rendering.v1.WorldRenderContext;
import net.minecraft.client.MinecraftClient;
import net.minecraft.client.render.BufferBuilder;
import net.minecraft.client.render.BufferRenderer;
import net.minecraft.client.render.GameRenderer;
import net.minecraft.client.render.Tessellator;
import net.minecraft.client.render.VertexFormat;
import net.minecraft.client.render.VertexFormats;
import net.minecraft.client.util.math.MatrixStack;
import net.minecraft.util.math.MathHelper;
import net.minecraft.util.math.RotationAxis;
import net.minecraft.util.math.Vec3d;
import org.joml.Matrix4f;

public class WorldEffectsRenderer {

    public static void render(WorldRenderContext context, ModuleManager modules) {
        MinecraftClient mc = MinecraftClient.getInstance();
        if (mc.player == null || context.matrixStack() == null) return;

        Vec3d cam = context.camera().getPos();
        float tickDelta = context.tickCounter().getTickDelta(true);
        double px = MathHelper.lerp(tickDelta, mc.player.prevX, mc.player.getX()) - cam.x;
        double py = MathHelper.lerp(tickDelta, mc.player.prevY, mc.player.getY()) - cam.y;
        double pz = MathHelper.lerp(tickDelta, mc.player.prevZ, mc.player.getZ()) - cam.z;

        MatrixStack matrices = context.matrixStack();

        if (modules.isEnabled("china_hat") && !mc.options.getPerspective().isFirstPerson()) {
            renderChinaHat(matrices, px, py + mc.player.getHeight() + 0.05, pz);
        }
        if (modules.isEnabled("cosmetic_halo") && !mc.options.getPerspective().isFirstPerson()) {
            renderHaloRing(matrices, px, py + mc.player.getHeight() + 0.32, pz);
        }
        if (modules.isEnabled("cosmetic_wings") && !mc.options.getPerspective().isFirstPerson()) {
            float yaw = MathHelper.lerp(tickDelta, mc.player.prevBodyYaw, mc.player.bodyYaw);
            renderWings(matrices, px, py + 1.1, pz, yaw);
        }
        if (modules.isEnabled("jump_circles") && !mc.player.isOnGround()) {
            renderJumpCircle(matrices, px, py + 0.02, pz);
        }
    }

    private static void renderChinaHat(MatrixStack matrices, double x, double y, double z) {
        matrices.push();
        matrices.translate(x, y, z);
        RenderSystem.enableBlend();
        RenderSystem.defaultBlendFunc();
        RenderSystem.disableCull();
        RenderSystem.setShader(GameRenderer::getPositionColorProgram);

        Matrix4f mat = matrices.peek().getPositionMatrix();
        BufferBuilder buffer = Tessellator.getInstance().begin(VertexFormat.DrawMode.TRIANGLE_FAN, VertexFormats.POSITION_COLOR);
        buffer.vertex(mat, 0f, 0.32f, 0f).color(108, 99, 255, 190);
        for (int i = 0; i <= 32; i++) {
            double angle = 2.0 * Math.PI * i / 32;
            buffer.vertex(mat, (float) (Math.cos(angle) * 0.52f), 0f, (float) (Math.sin(angle) * 0.52f))
                  .color(0, 210, 255, 130);
        }
        BufferRenderer.drawWithGlobalProgram(buffer.end());

        RenderSystem.enableCull();
        RenderSystem.disableBlend();
        matrices.pop();
    }

    private static void renderHaloRing(MatrixStack matrices, double x, double y, double z) {
        matrices.push();
        matrices.translate(x, y, z);
        RenderSystem.enableBlend();
        RenderSystem.defaultBlendFunc();
        RenderSystem.setShader(GameRenderer::getPositionColorProgram);

        Matrix4f mat = matrices.peek().getPositionMatrix();
        BufferBuilder buffer = Tessellator.getInstance().begin(VertexFormat.DrawMode.DEBUG_LINE_STRIP, VertexFormats.POSITION_COLOR);
        for (int i = 0; i <= 36; i++) {
            double angle = 2.0 * Math.PI * i / 36;
            buffer.vertex(mat, (float) (Math.cos(angle) * 0.36f), 0f, (float) (Math.sin(angle) * 0.36f))
                  .color(255, 184, 108, 220);
        }
        BufferRenderer.drawWithGlobalProgram(buffer.end());
        RenderSystem.disableBlend();
        matrices.pop();
    }

    private static void renderWings(MatrixStack matrices, double x, double y, double z, float bodyYaw) {
        matrices.push();
        matrices.translate(x, y, z);
        matrices.multiply(RotationAxis.POSITIVE_Y.rotationDegrees(-bodyYaw));
        float flap = (float) Math.sin(System.currentTimeMillis() * 0.005) * 18f;

        RenderSystem.enableBlend();
        RenderSystem.defaultBlendFunc();
        RenderSystem.disableCull();
        RenderSystem.setShader(GameRenderer::getPositionColorProgram);

        for (int side : new int[]{-1, 1}) {
            matrices.push();
            matrices.translate(side * 0.14f, 0f, -0.18f);
            matrices.multiply(RotationAxis.POSITIVE_Y.rotationDegrees(side * (25f + flap)));

            Matrix4f mat = matrices.peek().getPositionMatrix();
            BufferBuilder buffer = Tessellator.getInstance().begin(VertexFormat.DrawMode.TRIANGLES, VertexFormats.POSITION_COLOR);
            buffer.vertex(mat, 0f, 0.25f, 0f).color(108, 99, 255, 180);
            buffer.vertex(mat, side * 0.85f, 0.45f, -0.15f).color(0, 210, 255, 140);
            buffer.vertex(mat, side * 0.55f, -0.35f, -0.05f).color(255, 101, 132, 140);
            BufferRenderer.drawWithGlobalProgram(buffer.end());
            matrices.pop();
        }

        RenderSystem.enableCull();
        RenderSystem.disableBlend();
        matrices.pop();
    }

    private static void renderJumpCircle(MatrixStack matrices, double x, double y, double z) {
        float pulse = (float) ((System.currentTimeMillis() % 1000L) / 1000.0);
        float radius = 0.35f + pulse * 0.65f;
        int alpha = Math.max(20, (int) ((1.0f - pulse) * 200));

        matrices.push();
        matrices.translate(x, y, z);
        RenderSystem.enableBlend();
        RenderSystem.defaultBlendFunc();
        RenderSystem.setShader(GameRenderer::getPositionColorProgram);

        Matrix4f mat = matrices.peek().getPositionMatrix();
        BufferBuilder buffer = Tessellator.getInstance().begin(VertexFormat.DrawMode.DEBUG_LINE_STRIP, VertexFormats.POSITION_COLOR);
        for (int i = 0; i <= 32; i++) {
            double angle = 2.0 * Math.PI * i / 32;
            buffer.vertex(mat, (float) (Math.cos(angle) * radius), 0f, (float) (Math.sin(angle) * radius))
                  .color(67, 233, 123, alpha);
        }
        BufferRenderer.drawWithGlobalProgram(buffer.end());
        RenderSystem.disableBlend();
        matrices.pop();
    }
}
